# A proposal for partially reloadable configuration in H2O.

## Motivation

H2O currently has all its configuration determined at start time, it's done by reading a YAML file. Since https://github.com/h2o/h2o/pull/1022, `include` directives can be used to refer to different files. Reloading the configuration is done by sending a `HUP` signal to the running daemon, which spawns a new instance that will re-read the configuration files.

Spawning a new instance leads to closing client connections, which is detrimental to HTTP/2 in particular. Some use cases do require constant changes:
- Rapidly changing SSL configuration: the server manages a large amount of domains, and the SSL configuration is constantly updated.
- Changing `proxy.reverse.url` addresses (esp. in the context of https://github.com/h2o/h2o/pull/1277): the server has multiple backend addresses, and they keep changing depending on the availability of the backends

## Scope and notes

The goal of this proposal is not to make *all* configuration dynamic, but to provide the necessary infrastructure so that it's possible to make some configuration items re-loadable. It's important to note that by doing so, we're ruling out the possibility that a config change would trigger a full re-parsing of the main configuration file.

Some configuration items are interdependent: the SSL public and private key need to be loaded at the same time atomically wrt. to traffic handling.

It's desirable (but it's unclear to me whether it's mandatory) that all threads see the same values. For example if the configuration item `A` is rapidly updated from `0`, to `1`, to `2`, it's desirable that all threads either see:
- `0`, then `1`, then `2`
- `0`, then `2`

and not:

- some `0`, then `2`
- some `0`, then `1`, then `2`.


## The updating interface

A number of design decisions depend on how H2O will receive configuration updates from the user. There are two traditional ways to update configuration items:
- File monitoring
- Admin listener 

### File monitoring

File monitoring polls files or uses a mechanism such as `inotify` in order to listen to changes on the disk. In this way, configuration changes are naturally persistent, since if a crash were to happen, a restarting server would find the changed configuration.

For changes that need to happen atomically, such as loading a public and private key files, there's only one way to do so: use a symlink to a directory. This would be the procedure:
```shell
$ mkdir old new
$ ln -s old conf
$ ln -s new newconf
$ mv -T newconf conf # atomically changes the configuration directory
```
See https://rcrowley.org/2010/01/06/things-unix-can-do-atomically.html for an explanation of `mv -T`, and note that the atomicity doesn't apply to Mac OS X.

### Admin listener

This relies on a communication mechanism, possibly socket based (maybe implemented as an H2O handler, similar to `status`), where the user sends commands to update the configuration. This could be used to refer files on disk or not (as in: "update_SSL_keys(PrivPEM,PubPEM)" vs "update_SSL_keys(PrivPath,PubPath)"). It would be possible to make configuration changes persistent as well by updating the main config first, then sending a command.

## Configuration API

We would add a version of `h2o_configurator_define_command` that takes three additional parameters: a configuration group ID, a callback, and whether all threads need to be notified. When a change is detected (via the filesystem or via the admin interface), we would the notify the thread(s) of the change.

Question: What to do about the following example? 
```yaml
listen: &thelisten
  port: 8081
  ssl:
    certificate-file: examples/h2o/server.crt
    key-file: examples/h2o/server.key
hosts:
  "a.example.org":
    listen:
      <<: *thelisten
      port: 8082
```