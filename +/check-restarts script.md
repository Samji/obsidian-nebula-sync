
```ini
#!/bin/bash

RECIPIENT="sbenson@ccsc.staffs.sch.uk"
HOSTNAME=$(hostname)
DATE=$(date '+%A %d %B %Y')

# ── Gather data ────────────────────────────────────────────────────────────────

APPLIED=$(dnf history list --since="$(date -d 'yesterday 23:00' '+%Y-%m-%d %H:%M')" 2>/dev/null | tail -n +3 | grep -v "^$")
SERVICES=$(dnf needs-restarting -s 2>/dev/null)
REBOOT_OUTPUT=$(dnf needs-restarting -r 2>&1)
REBOOT_EXIT=$?

# Build associative array of advisory ID -> updated date from info output
declare -A DATES
current_id=""
while IFS= read -r line; do
    if [[ "$line" =~ Update\ ID:\ (RLSA-[0-9:]+) ]]; then
        current_id="${BASH_REMATCH[1]}"
    elif [[ "$line" =~ Updated:\ ([0-9]{4}-[0-9]{2}-[0-9]{2}) ]]; then
        if [ -n "$current_id" ]; then
            DATES["$current_id"]="${BASH_REMATCH[1]}"
        fi
    fi
done < <(dnf updateinfo info security 2>/dev/null)

# Get pending list (filtered)
PENDING=$(dnf updateinfo list security 2>/dev/null | grep -v "Last metadata")

# ── HTML helpers ───────────────────────────────────────────────────────────────

section() {
    local title="$1"
    local content="$2"
    local status="$3"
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

# ── Build pending updates table ────────────────────────────────────────────────

build_pending_rows() {
    local header="<tr>
        <td style='padding:6px 10px;background:#f9f9f9;font-family:sans-serif;font-size:11px;font-weight:700;color:#888;text-transform:uppercase;border-bottom:2px solid #e0e0e0;'>Advisory</td>
        <td style='padding:6px 10px;background:#f9f9f9;font-family:sans-serif;font-size:11px;font-weight:700;color:#888;text-transform:uppercase;border-bottom:2px solid #e0e0e0;'>Severity</td>
        <td style='padding:6px 10px;background:#f9f9f9;font-family:sans-serif;font-size:11px;font-weight:700;color:#888;text-transform:uppercase;border-bottom:2px solid #e0e0e0;'>Package</td>
        <td style='padding:6px 10px;background:#f9f9f9;font-family:sans-serif;font-size:11px;font-weight:700;color:#888;text-transform:uppercase;border-bottom:2px solid #e0e0e0;'>Updated</td>
    </tr>"
    echo "$header"

    while IFS= read -r line; do
        [ -z "$line" ] && continue
        if [[ "$line" =~ ^(RLSA-[0-9:]+)[[:space:]]+(.*\/Sec\.)[[:space:]]+(.*) ]]; then
            advisory="${BASH_REMATCH[1]}"
            severity="${BASH_REMATCH[2]}"
            package="${BASH_REMATCH[3]}"
            short_package=$(echo "$package" | sed 's/\.module+.*$//' | sed 's/\.el[0-9].*$//')
            date="${DATES[$advisory]:-—}"
            case "$severity" in
                Important*) sc="#c0392b" ;;
                Moderate*)  sc="#e67e22" ;;
                Low*)       sc="#27ae60" ;;
                *)          sc="#555"    ;;
            esac
            echo "<tr>
                <td style='padding:6px 10px;border-bottom:1px solid #eee;font-family:monospace;font-size:12px;color:#555;'>$advisory</td>
                <td style='padding:6px 10px;border-bottom:1px solid #eee;font-weight:600;color:$sc;font-size:12px;white-space:nowrap;'>$severity</td>
                <td style='padding:6px 10px;border-bottom:1px solid #eee;font-family:monospace;font-size:12px;'>$short_package</td>
                <td style='padding:6px 10px;border-bottom:1px solid #eee;font-family:monospace;font-size:12px;color:#888;white-space:nowrap;'>$date</td>
            </tr>"
        fi
    done <<< "$1"
}

# ── Build each section ─────────────────────────────────────────────────────────

# Applied
if [ -n "$APPLIED" ]; then
    ROWS=""
    while IFS= read -r line; do
        [ -z "$line" ] && continue
        ROWS+="<tr><td style='padding:6px 10px;border-bottom:1px solid #eee;font-family:monospace;font-size:13px;'>$line</td></tr>"
    done <<< "$APPLIED"
    APPLIED_SEC=$(section "Security Updates Applied Tonight" "$ROWS" "info")
else
    APPLIED_SEC=$(section "Security Updates Applied Tonight" "$(plain_row 'None applied tonight')" "ok")
fi

# Pending
if [ -n "$PENDING" ]; then
    PENDING_ROWS=$(build_pending_rows "$PENDING")
    PENDING_SEC=$(section "Security Updates Pending" "$PENDING_ROWS" "warn")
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

# ── Assemble HTML ──────────────────────────────────────────────────────────────

HTML="<!DOCTYPE html>
<html>
<body style='margin:0;padding:0;background:#f5f5f5;'>
<table width='100%' cellpadding='0' cellspacing='0' style='background:#f5f5f5;padding:20px 0;'>
  <tr><td align='center'>
    <table width='620' cellpadding='0' cellspacing='0' style='background:#fff;border-radius:8px;overflow:hidden;box-shadow:0 1px 4px rgba(0,0,0,0.1);'>

      <tr><td style='background:#1a1a2e;padding:20px 24px;'>
        <p style='margin:0;font-family:sans-serif;font-size:18px;font-weight:700;color:#fff;'>🖥️ $HOSTNAME</p>
        <p style='margin:4px 0 0;font-family:sans-serif;font-size:13px;color:#aaa;'>Nightly Security Report — $DATE</p>
      </td></tr>

      <tr><td style='padding:20px 24px;'>
        $APPLIED_SEC
        $PENDING_SEC
        $SERVICES_SEC
        $REBOOT_SEC
      </td></tr>

      <tr><td style='background:#f5f5f5;padding:12px 24px;border-top:1px solid #e0e0e0;'>
        <p style='margin:0;font-family:sans-serif;font-size:11px;color:#999;'>Generated by check-restarts.sh on $HOSTNAME</p>
      </td></tr>

    </table>
  </td></tr>
</table>
</body>
</html>"

# ── Send ───────────────────────────────────────────────────────────────────────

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