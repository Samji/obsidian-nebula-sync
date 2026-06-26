---
cssclasses:
  - wide-page
---
#### Webserver Update Routine

```bash
sudo dnf updateinfo list security
sudo dnf history
sudo dnf history info <ID>
```


| What                           | When              | How                 |
| ------------------------------ | ----------------- | ------------------- |
| Security updates applied       | Nightly, 11pm     | [[dnf-automatic]]   |
| Check if services need restart | Morning email     | [[#Restarts]]       |
| Restart Apache/MySQL if needed | End of school day | Manual, 5 mins      |
| Reboot for kernel updates      | Saturday morning  | Manual or scheduled |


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

check [[dnf-automatic]] for how its configured

### Restarts
After security updates, services need a restart to pick up patched libraries

```bash
sudo dnf needs-restarting -s # Lists services that need restarting
sudo dnf needs-restarting -r # Lists services that need a server reboot
```

needs restarting script (/usr/local/bin/check-restarts.sh):

```bash
#!/bin/bash

RECIPIENT="sbenson@ccsc.staffs.sch.uk"
HOSTNAME=$(hostname)
DATE=$(date '+%A %d %B %Y')

# Gather data
APPLIED=$(dnf history list --since="$(date -d 'yesterday 23:00' '+%Y-%m-%d %H:%M')" 2>/dev/null | tail -n +3 | grep -v "^$")
PENDING=$(dnf updateinfo list security 2>/dev/null | grep -v "Last metadata")
SERVICES=$(dnf needs-restarting -s 2>/dev/null)
REBOOT_OUTPUT=$(dnf needs-restarting -r 2>&1)
REBOOT_EXIT=$?

# Helper to wrap rows
make_rows() {
    local input="$1"
    local color="$2"
    while IFS= read -r line; do
        [ -z "$line" ] && continue
        # Split RLSA lines into advisory / severity / package
        if [[ "$line" =~ ^(RLSA-[0-9:]+)[[:space:]]+(.*\/Sec\.)[[:space:]]+(.*) ]]; then
            advisory="${BASH_REMATCH[1]}"
            severity="${BASH_REMATCH[2]}"
            package="${BASH_REMATCH[3]}"
            # Severity colour
            case "$severity" in
                Important*) sc="#c0392b" ;;
                Moderate*)  sc="#e67e22" ;;
                Low*)       sc="#27ae60" ;;
                *)          sc="#555"    ;;
            esac
            echo "<tr><td style='padding:6px 10px;border-bottom:1px solid #eee;font-family:monospace;font-size:13px;color:#555;'>$advisory</td><td style='padding:6px 10px;border-bottom:1px solid #eee;font-weight:600;color:$sc;font-size:13px;'>$severity</td><td style='padding:6px 10px;border-bottom:1px solid #eee;font-family:monospace;font-size:13px;'>$package</td></tr>"
        else
            echo "<tr><td colspan='3' style='padding:6px 10px;border-bottom:1px solid #eee;font-family:monospace;font-size:13px;color:$color;'>$line</td></tr>"
        fi
    done <<< "$input"
}

section() {
    local title="$1"
    local content="$2"
    local status="$3"   # ok | warn | info
    case "$status" in
        warn) sc="#c0392b"; icon="⚠️" ;;
        ok)   sc="#27ae60"; icon="✓"  ;;
        *)    sc="#2980b9"; icon="ℹ️"  ;;
    esac
    echo "
    <table width='100%' cellpadding='0' cellspacing='0' style='margin-bottom:20px;border:1px solid #e0e0e0;border-radius:6px;overflow:hidden;'>
      <tr><td style='background:$sc;padding:10px 14px;color:#fff;font-family:sans-serif;font-size:14px;font-weight:600;'>$icon $title</td></tr>
      <tr><td style='padding:0;'>
        <table width='100%' cellpadding='0' cellspacing='0'>$content</table>
      </td></tr>
    </table>"
}

plain_row() {
    echo "<tr><td style='padding:10px 14px;font-family:sans-serif;font-size:13px;color:#333;'>$1</td></tr>"
}

# Build sections

# Applied updates
if [ -n "$APPLIED" ]; then
    APPLIED_HTML=$(make_rows "$APPLIED" "#333")
    APPLIED_SEC=$(section "Security Updates Applied Tonight" "$APPLIED_HTML" "info")
else
    APPLIED_SEC=$(section "Security Updates Applied Tonight" "$(plain_row 'None applied tonight')" "ok")
fi

# Pending updates
if [ -n "$PENDING" ]; then
    PENDING_HTML=$(make_rows "$PENDING" "#333")
    PENDING_SEC=$(section "Security Updates Pending" "$PENDING_HTML" "warn")
else
    PENDING_SEC=$(section "Security Updates Pending" "$(plain_row 'None — all clear')" "ok")
fi

# Services
if [ -n "$SERVICES" ]; then
    ROWS=""
    while IFS= read -r line; do
        [ -z "$line" ] && continue
        ROWS+="<tr><td style='padding:6px 10px;border-bottom:1px solid #eee;font-family:monospace;font-size:13px;'>$line</td></tr>"
    done <<< "$SERVICES"
    SERVICES_SEC=$(section "Services Needing Restart" "$ROWS" "warn")
else
    SERVICES_SEC=$(section "Services Needing Restart" "$(plain_row 'None')" "ok")
fi

# Reboot
if [ "$REBOOT_EXIT" = "1" ]; then
    REBOOT_SEC=$(section "Reboot Required" "$(plain_row "$REBOOT_OUTPUT")" "warn")
else
    REBOOT_SEC=$(section "Reboot Required" "$(plain_row 'No reboot needed')" "ok")
fi

# Assemble full HTML email
HTML="
<!DOCTYPE html>
<html>
<body style='margin:0;padding:0;background:#f5f5f5;'>
<table width='100%' cellpadding='0' cellspacing='0' style='background:#f5f5f5;padding:20px 0;'>
  <tr><td align='center'>
    <table width='600' cellpadding='0' cellspacing='0' style='background:#fff;border-radius:8px;overflow:hidden;box-shadow:0 1px 4px rgba(0,0,0,0.1);'>

      <!-- Header -->
      <tr><td style='background:#1a1a2e;padding:20px 24px;'>
        <p style='margin:0;font-family:sans-serif;font-size:18px;font-weight:700;color:#fff;'>🖥️ $HOSTNAME</p>
        <p style='margin:4px 0 0;font-family:sans-serif;font-size:13px;color:#aaa;'>Nightly Security Report — $DATE</p>
      </td></tr>

      <!-- Body -->
      <tr><td style='padding:20px 24px;'>
        $APPLIED_SEC
        $PENDING_SEC
        $SERVICES_SEC
        $REBOOT_SEC
      </td></tr>

      <!-- Footer -->
      <tr><td style='background:#f5f5f5;padding:12px 24px;border-top:1px solid #e0e0e0;'>
        <p style='margin:0;font-family:sans-serif;font-size:11px;color:#999;'>Generated by check-restarts.sh on $HOSTNAME</p>
      </td></tr>

    </table>
  </td></tr>
</table>
</body>
</html>"

# Send as HTML email
TMPFILE=$(mktemp /tmp/mailXXXXXX.html) 

{ 
  echo "To: $RECIPIENT" 
  echo "From: ittechreports@ccsc.staffs.sch.uk" 
  echo "Subject: [$HOSTNAME] Nightly Security Report - $DATE" 
  echo "MIME-Version: 1.0" 
  echo "Content-Type: text/html; charset=UTF-8" 
  echo "" 
  echo "$HTML" 
} > "$TMPFILE" 

msmtp --read-envelope-from -t < "$TMPFILE" 
rm -f "$TMPFILE"
```

### Emails

**check-restarts.sh → s-nail → msmtp → Office 365**

1. check-restarts.sh runs `dnf needs-restarting -s` and captures the output into `$SERVICES`
2. If `$SERVICES` has content, the script pipes the body text to the `mail` command with a subject and recipient
3. `mail` is s-nail — it constructs the properly formatted email (headers, subject, body)
4. s-nail then hands it off to `/usr/sbin/sendmail` to actually send it
5. `/usr/sbin/sendmail` is not real sendmail — it's the msmtp symlink
6. msmtp picks it up and relays it to smtp.office365.com
7. It arrives in my inbox

Install [[msmtp]] - the modern replacement to sendmail that can deal with microsoft auth

```bash
sudo dnf install msmtp
sudo ln -sf /usr/bin/msmtp /usr/sbin/sendmail
```

follow the instructions in [[msmtp]] to setup office365 auth

msmtp on its own is rather bare - it just handles the SMTP transport, it doesn't construct the email headers like subject and body.

[[s-nail]] needed installing:

```bash
sudo dnf install s-nail
```

- [[msmtp]] handles sending (SMTP transport to Office 365)
- [[s-nail]] provides the `mail` command which constructs the email properly (subject, headers, body)
- The two work together — s-nail builds it, msmtp sends it

----
### Stale Mentions
[[yum-utils]] - not needed on the webservers