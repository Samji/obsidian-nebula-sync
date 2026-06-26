- [[sendmail]] is the veteran (and complex) MTA that's been around since the 80s
- msmtp is a lightweight modern alternative designed specifically for "just relay this email to a smarthost"
- Your use case (relay to Office 365) is exactly what msmtp is built for
- No reason to swap — msmtp is the better tool for this job

```bash
sudo dnf install msmtp
sudo ln -sf /usr/bin/msmtp /usr/sbin/sendmail
```

configure msmtp:
- create /etc/msmtprc

```ini
# Default settings
defaults
auth on
tls on
tls_trust_file /etc/pki/tls/certs/ca-bundle.crt
logfile /var/log/msmtp.log

# Office 365 account
account office365
host smtp.office365.com
port 587
from ittechreports@ccsc.staffs.sch.uk
user sbenson@ccsc.staffs.sch.uk
password yourpassword

# Use this account by default
account default : office365
```

- lock it down as it has a password:
```bash
sudo chmod 600 /etc/msmtprc
```

- test it:

```bash
echo "message" | msmtp sbenson@ccsc.staffs.sch.uk
```