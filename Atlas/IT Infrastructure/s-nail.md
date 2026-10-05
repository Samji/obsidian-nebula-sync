s-nail is a command line mail client that provides the `mail` command on Rocky Linux 9, replacing the older `mailx` package. In our setup it works alongside msmtp — s-nail handles constructing the email correctly (subject line, headers, body) when called from scripts like check-restarts.sh with the simple `mail -s "subject"` syntax, while msmtp handles the actual sending to Office 365. Without s-nail you would have to manually construct raw email headers which adds unnecessary complexity to scripts.

```bash
sudo dnf install s-nail
```

test it:
```bash
echo "Body of the email" | mail -s "Message subject" sbenson@ccsc.staffs.sch.uk
```
