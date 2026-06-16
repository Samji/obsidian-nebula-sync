Claude came up with a quite easy to implement way to deal with webserver updates.

I mentioned how on top of the updates for Joomla I was and that i had the major updates in mind for a future date. But I was knocked when it was revealed there was a http2 security vulnerability that the webserver security updates would have caught. It exposed a hole in my webserver plans.

Claude gave a good run down list so I've started with the sandbox server:

```bash
sudo dnf update --security
```

there was a lot of updates for the sandbox server but they all updated!

```bash
sudo dnf install dnf-automatic
```

this updated python and installed [[dnf-automatic]]

### Restarts
After security updates, services need a restart to pick up patched libraries

```bash
sudo dnf install yum-utils
```

this installed [[yum-utils]]

but its not needed on the webservers so I uninstalled it

### Stale Mentions
[[yum-utils]] - not needed on the webservers