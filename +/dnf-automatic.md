dnf-automatic handles automatic updates on Rocky Linux
I have set it to auto update SECURITY updates at 11pm every night
I am waiting to see if it sends me an email tonight
can i just run it off now as a test?

SANDBOX: Installed
LiveServer: Not Installed

# Installation
```bash
sudo dnf install dnf-automatic
```


Updated entries on the sandbox webserver:
```ini
upgrade_type = security
apply_updates = yes
reboot = never
emit_via = email
email_to = sbenson@ccsc.staffs.sch.uk
email_from = ittechreports@ccsc.staffs.sch.uk
```

Schedule it to run at a quiet time:
```bash
sudo systemctl enable --now dnf-automatic.timer
```

```bash
sudo systemctl edit dnf-automatic.timer
```

```ini
[Timer]
OnCalendar=
OnCalendar=*-*-* 23:00:00
RandomizedDelaySec=0
Persistent=true
```

- The empty OnCalendar clears the entry before you add the entry
- Persistent true ensures it still runs at night if the server is restarted in the day