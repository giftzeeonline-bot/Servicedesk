# Module 5: Technical Fundamentals for Support

## Overview
Service desk analysts must understand common IT infrastructure, tools, and platforms to troubleshoot effectively. This module covers operating systems, networking, hardware, software, and authentication—the technical foundation of most support issues.

---

## 5.1 Operating Systems

### 5.1.1 Microsoft Windows Support

**Windows Versions** (Common in enterprise)
- **Windows 10**: Released 2015, still widely used
- **Windows 11**: Latest version, slow enterprise adoption
- **Server 2019/2022**: Enterprise server operating system

**Common Windows Issues**

**User Profile Corruption**
- Symptoms: Won't log in, missing files, slow login
- Cause: Corrupt registry, incomplete updates
- Solution:
  1. Create new user account
  2. Copy documents from old to new profile
  3. Delete old profile in System Properties
  4. Restart

**Windows Updates Failing**
- Symptoms: Update refuses to install, error codes
- Troubleshooting:
  1. Restart computer
  2. Run Windows Update Troubleshooter
  3. Check disk space (need 5GB+ free)
  4. Check Windows Update service is running
  5. If stuck, manually roll back update

**Active Directory/Domain Issues**
- Can't log in with domain credentials
- Symptoms: Only local account works
- Cause: Domain connectivity, clock skew, AD replication
- Solution:
  1. Check time/date are correct
  2. Restart and try again
  3. Rejoin domain if serious
  4. Escalate if persistent

**Services Not Starting**
- Application won't start, says service unavailable
- Check:
  1. Task Manager → Services → Is service running?
  2. Services app → Right-click service → Start
  3. Check startup type (Automatic vs Manual)
  4. Check service dependencies (other services it needs)

### 5.1.2 Apple macOS Support

**Common Versions**
- **Big Sur, Monterey, Ventura, Sonoma**: Recent releases
- Enterprise adoption slower than Windows
- Often BYOD (personal device)

**Key macOS Features**

**Keychain**
- Password manager in macOS
- Stores Wi-Fi passwords, app passwords
- If corrupted or locked, can prevent logins
- Repair: Keychain Reset Utility or Professional Keychains Manager

**System Preferences vs. Settings**
- Older Macs: System Preferences
- Newer Macs: System Settings
- Navigate similarly to Windows Settings

**common Issues**

**Wi-Fi Dropping**
- Intermittent disconnection
- Checklist:
  1. Check Wi-Fi signal strength (must be -40 dBm or better)
  2. Forget network and reconnect
  3. Update network drivers
  4. Disable Bluetooth if nearby (interference)
  5. Reset Wi-Fi module

**Software Installation Permission Denied**
- "Unidentified Developer" message
- Workaround: Right-click App→ Open→ Open (bypasses Gatekeeper)
- Or: System Settings → Security → Allow Unidentified Developers

**Disk Full / Performance Degradation**
- Checklist:
  1. Open Disk Utility
  2. Check available space (need >10% free)
  3. Empty Trash
  4. Clear caches: ~/Library/Caches
  5. Remove old application support files

### 5.1.3 Linux Basics

**Linux in Enterprise**
- Often used for servers, rarely for end-user desktops
- Service desk may encounter Linux servers during troubleshooting

**Basic Commands (Terminal)**
```
ls: List files
cd: Change directory
pwd: Print working directory
cat: Display file contents
grep: Find text in files
ps: Show running processes
sudo: Run as administrator
apt/yum: Package installer (apt for Debian, yum for Red Hat)
```

**Common Issues**

**Package Installation Fails**
```
apt update (refreshes package list)
apt upgrade (installs available updates)
apt install [package] (installs specific package)
```

**Service Not Running**
```
systemctl status [service-name]: Check status
systemctl start [service-name]: Start service
systemctl restart [service-name]: Restart service
systemctl enable [service-name]: Auto-start on boot
```

**Disk Space / Filesystem**
```
df -h (show disk usage)
du -sh [directory] (show size of directory)
rm -rf [path] (delete files—be careful!)
```

**Permissions Issues**
```
ls -l (show file permissions)
chmod 755 [file] (change permissions)
chown user:group [file] (change ownership)
```

### 5.1.4 OS Troubleshooting Approaches

**Restart**
- Simple but effective
- Fixes 40% of issues
- Clear memory leaks, cached issues
- Always try first (after saving work)

**Safe Mode**
- Windows: Boot into Safe Mode (F8 during startup)
- Loads only essential drivers and services
- Helps identify if third-party software is the issue
- macOS: Restart while holding Shift

**Recovery Tools**

**Windows System Restore**
```
System → About → System Protection → System Restore
Rolling back to restore point before issue started
Restores system files, not personal documents
```

**Event Viewer** (Windows)
```
Check error logs before asking user:
Event Viewer → Windows Logs → System (or Application)
Red X = Errors, Yellow ! = Warnings
Note error codes and descriptions
Google error code: Usually finds solutions
```

**Console and Logs**
- Windows: Command Prompt or PowerShell
- macOS: Terminal
- Linux: Terminal
- Run diagnostics (ipconfig, systeminfo, dmesg)

---

## 5.2 Networking Essentials

### 5.2.1 Network Fundamentals

**Internet Protocol (IP) Basics**
- Each device has unique IP address
- **IPv4**: 192.168.1.5 (32-bit, running out)
- **IPv6**: 2001:0db8:ac10:fe01 (128-bit, future)
- Subnet mask shows network range (e.g., 255.255.255.0)

**Gateway**
- Router's IP address
- Where packets go when leaving network
- Default gateway: 192.168.1.1 (home networks)

**DNS (Domain Name System)**
- Converts names to IPs
- example.com → 93.184.216.34
- **DNS Server**: IP of server doing the lookup
- Common: 8.8.8.8 (Google), 1.1.1.1 (Cloudflare)

**DHCP (Dynamic Host Configuration Protocol)**
- Automatically assigns IP, gateway, DNS
- Faster than manual assignment
- Typical assignment: 24 hours
- Renewal happens before expiration

### 5.2.2 Local Network Troubleshooting

**Connectivity Tools**

**Ping**
```
ping 8.8.8.8 (test if you can reach an IP)
Successful: "Reply from 8.8.8.8: bytes=32"
Failure: "Request timed out" (can't reach target)
```

**ipconfig / ifconfig**
```
Windows: ipconfig
macOS/Linux: ifconfig
Shows IP, subnet, gateway, DHCP server
Critical for diagnosing IP-related issues
```

**nslookup / dig**
```
nslookup example.com (resolve domain name)
Shows IP address and which DNS server answered
Failure: Can't resolve domain (DNS issue)
```

**Network Troubleshooting Flow**
```
"Can't access website"
  ↓
ping 8.8.8.8? YES → DNS issue
ping 8.8.8.8? NO → Connectivity issue
  ↓
Check IP / Gateway (ipconfig)
Check DNS (nslookup)
Check adapter status (enabled/disabled?)
Check Wi-Fi signal strength
Restart adapter: ipconfig /release then /renew
```

**Wi-Fi vs. Wired**
- **Wired (Ethernet)**: More reliable, faster, not affected by interference
- **Wi-Fi**: Convenient, mobile, susceptible to interference
- If Wi-Fi slow, try wired to rule out device issue

### 5.2.3 Remote Connectivity and VPN Support

**VPN (Virtual Private Network)**
- Encrypts connection to company network
- Allows remote workers to access secure systems
- Requires client software and credentials
- Common: Cisco AnyConnect, Fortinet, OpenVPN

**Common VPN Issues**

**Can't Connect**
1. Verify credentials (check caps lock)
2. Check if behind firewall blocking VPN ports (443, 1194)
3. Restart VPN client
4. Reinstall VPN client if corrupted
5. Try from different network to isolate issue

**Connected but No Internet**
- VPN split tunneling disabled (all traffic through VPN)
- Check if internal resources accessible (ping server)
- If partial access, may be intentional policy
- Contact IT to enable split tunneling if appropriate

**Slow VPN**
- VPN encryption adds overhead
- Check internet speed first (baseline)
- Peak hours may be congested
- Wired (Ethernet) faster than Wi-Fi over VPN

### 5.2.4 Security-Related Network Issues

**Firewall Blocks**
- Service unreachable: May be firewall blocked
- Verify firewall is working (can ping but not connect to port)
- Request firewall rule from security team
- Corporate firewall may block certain sites (intentional)

**Proxy Issues**
- Corporate proxy intercepts HTTP traffic
- May need proxy authentication
- Some sites don't work through proxy (misconfiguration)
- Escalate to network team

**SSL/TLS Errors**
- "Not Secure" warning, "Certificate Error"
- Site certificate expired or doesn't match
- May be intercepted by corporate proxy/firewall
- "Expired Certificate" = True security issue, don't bypass

---

## 5.3 Hardware and Peripherals

### 5.3.1 Desktop and Laptop Hardware

**Power Issues**
- Computer won't start
- Checklist:
  1. Is power cable firmly seated?
  2. Test with different outlet
  3. Try removing battery (laptops), wait 10 seconds, reinsert
  4. Listen for fan, see if lights turn on
  5. May be hardware failure (escalate)

**POST (Power-On Self-Test)**
- Beeping codes on startup indicate issues
- Different beep patterns = different problems
- Example: 1 beep = normal, continuous beeping = memory issue
- Consult hardware manual or manufacturer

**Disk Issues**
- Symptoms: Files missing, "disk read error," very slow
- Check: Disk space usage (Settings → Storage)
- Solution: Delete unneeded files, uninstall applications
- If data loss or inaccessible, escalate (data recovery)

**Memory (RAM)**
- More RAM = faster multitasking
- Check: Task Manager → Performance → Memory
- If 90%+ used, close applications or upgrade RAM

**Overheating**
- Symptoms: Loud fan, computer shutting down
- Check: Vents clear of dust
- Solution: Clean vents, improve ventilation
- May need repaste (thermal paste replacement) if aged

### 5.3.2 Printers and Imaging Devices

**Printer Connection**
- Network printer: IP address configurable
- USB printer: Connected to specific computer
- Both types require drivers

**Common Issues**

**Printer Not Responding**
1. Ping network printer's IP address
2. Restart printer (on/off, wait 30 seconds)
3. Check printer for error messages or low toner/paper
4. Reboot computer

**Stuck Print Job**
```
Windows:
1. Settings → Devices → Printers
2. Click printer name → Open queue
3. Click stuck job → Cancel
4. If won't cancel: Restart Print Spooler service
   net stop spooler
   net start spooler
macOS:
1. System Preferences → Printers → Select printer
2. Delete job from queue
```

**Poor Print Quality**
- Low toner/ink (refill/replace)
- Dirty pickup rollers (clean)
- Wrong paper type (match settings to paper)
- Network interference (move closer, wired connection)

**Driver Installation**
- Driver = software allowing OS to communicate with printer
- Download from manufacturer website
- Usually automatic on installation
- Update if website has newer version

### 5.3.3 Peripheral Devices

**USB Devices** (mouse, keyboard, webcam, external drive)
- Not detected: Try different USB port
- Restart computer if needed
- Update drivers if available
- Replace USB cable if suspect issue

**External Drives**
- Not recognized: Restart computer, try different USB port
- Doesn't show in File Explorer: Right-click Computer → Manage → Disk Management
- Appears but can't access: File system issue (format or replace)

**Docking Stations**
- Connects laptop to monitor, peripherals, network
- Not working:
  1. Restart computer while docked
  2. Update docking station drivers
  3. Reseat connection (unplug/replug firmly)
  4. Try different USB-C/USB cable

**Monitor Issues**
- No display: Check cable is fully seated, try different cable
- Blurry or wrong resolution: Right-click desktop → Display settings
- Only one monitor detected: Click "Detect displays"

---

## 5.4 Software and Applications

### 5.4.1 Application Lifecycle Support

**Installation**
- Download from trusted source
- Run installer or copy to Applications folder
- Grant permissions when prompted
- Configure initial settings

**Updates**
- Security patches fix vulnerabilities
- Bug fixes improve stability
- Feature updates add functionality
- Check Application Settings → Check for Updates

**Licensing**
- Ensure software is properly licensed
- Volume licensing for organizations
- Some software requires activation/registration
- Unlicensed software = security risk

### 5.4.2 Productivity and Collaboration Tools

**Microsoft 365** (Office cloud subscription)
- Includes: Word, Excel, PowerPoint, Outlook, OneDrive, Teams
- Installation via Microsoft Account
- Licensing tied to user account
- Updates automatic in cloud version

**Common Issues**
- "Office not activated": Sign in with correct Microsoft account
- "Not installed": Download from office.com with MSA
- "Add-in not working": Disable/enable, update Office

**Google Workspace**
- Cloud-based: Gmail, Meet, Docs, Sheets, Drive
- Accessed via browser
- No installation needed
- Syncing issues: Check internet connectivity

**Slack / Teams**
- Instant messaging and collaboration
- Desktop client + web access
- User setup: Invite, join workspace, configure notifications
- Channel creation and permissions

### 5.4.3 Browser and Web Application Support

**Browser Troubleshooting**

**Website Won't Load**
1. Check internet connection (ping google.com)
2. Try different website (rule out browser issue)
3. Clear browser cache (Settings → Clear History)
4. Try different browser
5. Incognito mode (disables extensions, try it)

**Slow Performance**
- Too many tabs open (each uses RAM)
- Extensions slowing page load
- Outdated browser
- Update browser to latest version

**Add-ons and Extensions**
- Enhance browser functionality
- Can improve or degrade performance
- Malicious extensions = security risk
- Disable suspicious extensions

**Web Application Login**
- Cookies store login: "Remember Me"
- Clear cookies if "session expired"
- Error message usually indicates issue
- Report exact error to IT support

### 5.4.4 Application Performance Issues

**Crashes**
- Sudden exit without warning
- Note message shown before crash
- Try: Restart application, restart computer
- Check for application updates
- Uninstall/reinstall if persistent

**Hangs/Freezing**
- Application stops responding
- Task Manager → End Task
- Check disk space (may be out of space)
- Check RAM usage (may need upgrade)
- Try working with fewer open files

**Slow Launch**
- Long time to open application
- Usual for first startup after restart
- Too many startup programs: Disable unnecessary startup items
- Disk nearly full: Free up space

---

## 5.5 Email, Collaboration, and Productivity Platforms

### 5.5.1 Email Client Support

**Configuration Basics**
- **Email address**: user@company.com
- **Server** (IMAP/POP):
  - IMAP: Synchronizes with server, good for multiple devices
  - POP: Downloads to device, better for offline
- **Port**: Usually 993 (IMAP), 995 (POP)
- **Authentication**: Encrypted (TLS/SSL)

**Outlook Desktop Client**
- Configuration: File → Account Settings → Email → +Add
- Common error "Authentication Failed": Ask user credentials (case-sensitive)
- Sync issue: Restart Outlook, check account setup

**Gmail / Google Workspace**
- Browser-based (no download needed)
- App passwords for third-party clients (not Google password)
- Sync with Outlook/Apple Mail: Use IMAP configuration

**Mobile Email**
- Configuration: Settings → Mail → Accounts → Add Account
- User enters email/password, app auto-configures usually
- MFA may add complexity (app-specific password needed)

### 5.5.2 Server-Side Mail Support

**Mailbox Issues** (server-side)
- User can access mail on web but not client
- Check mailbox isn't full (quota exceeded)
- Mailbox may be corrupted: Recover from backup
- Client settings issue: Re-add email account

**Shared Mailboxes**
- Multiple users access same mailbox (support@company.com)
- Grant access in Active Directory or Exchange admin
- User adds mailbox to their Outlook
- Permissions: Full Access allows changing settings

**Distribution Lists / Groups**
- Email address that forwards to group
- Example: sales@company.com → all salespeople
- Managed in Active Directory
- Request addition/removal from IT

**Mail Flow Issues**
- Email not sending: Check storage quota
- Email not receiving: Check firewall, delivery rules
- Email in wrong folder: Check rules (some mail auto- 

sorts)
- Spam filtering too aggressive: Whitelist sender

### 5.5.3 Calendars, Contacts, and Collaboration

**Calendar Sharing**
- User can share calendar with others
- Grant permission (Read, Modify)
- Users open shared calendar to view availability
- Delegation: Allow another person to manage your calendar

**Contact Management**
- Contacts stored locally or in cloud
- Sync issues: Check account settings
- Corporate directory: Usually read-only, for lookup
- Personal contacts: Sync across devices

**File Sharing**
- OneDrive, Google Drive, SharePoint
- Drag files into folder to upload
- Share button to grant access to others
- Broken link: Recipient may not have permission (check sharing settings)

---

## 5.6 Access and Authentication

### 5.6.1 Account Management

**Password Resets**
- Most common support request
- Verify identity: Security questions, old password, email verification
- Set temporary password user must change at next login
- Communicate securely (not via email plaintext)

**Account Unlock**
- Multiple failed login attempts lock account
- Unlock in Active Directory or identity system
- User can try again after unlock
- May be intentional security measure (suspicious activity)

### 5.6.2 Multi-Factor Authentication (MFA)

**Common Types**
- **SMS**: Text message with 6-digit code (least secure)
- **Authenticator App**: Time-based codes (Google Authenticator, Authy)
- **Hardware Token**: Physical device with code
- **Push Notification**: "Approve login" on phone
- **Biometric**: Fingerprint, face recognition

**MFA Failures**
- Code expired: Codes typically 30 seconds, user must hurry
- Wrong phone number on file: Verify and update
- Lost or new phone: Recovery codes, fallback methods
- App misconfigured: Remove and re-add account

### 5.6.3 Single Sign-On (SSO) and Identity Providers

**How SSO Works**
```
User → Click "Login with Company Account"
     → Redirected to identity provider (Azure AD, Okta)
     → User enters credentials once
     → Authentication token issued
     → User can access multiple applications without re-entering password
```

**Common SSO Systems**
- **Azure AD** (Microsoft)
- **Okta**
- **Onelogin**
- **Google Identity**

**SSO Troubleshooting**
- "Invalid credentials": Check if account active in identity system
- "Session expired": Re-authenticate
- "Application not configured": Request app administrator to add
- "Can't log out completely": Clear browser cookies

### 5.6.4 Access Governance

**Role-Based Access Control (RBAC)**
- User role determines permissions
- Example roles: Developer, Manager, HR, Finance
- Each role has specific application/system access
- Change role when user changes role

**Least Privilege Principle**
- Users get minimum access needed for job
- Not: "Give everyone full administrator"
- Regular review: Remove access users no longer need
- Reduces risk if account is compromised

**Access Requests**
- User requests access to new system or application
- Manager approves
- IT grants access
- Track for audit purposes

---

## Key Takeaways

1. **Operating systems**: Windows, macOS, Linux each have unique characteristics
2. **Networking**: IP, DNS, DHCP, VPN fundamentals enable troubleshooting
3. **Hardware**: Know basic components and troubleshooting approaches
4. **Software**: Installation, updates, and licensing are critical
5. **Email and collaboration**: Complex but essential platforms
6. **Authentication**: Passwords, MFA, SSO enable secure access

---

## Study Focus

- Describe Windows, macOS, and Linux user profiles
- Explain IPv4 addressing and DHCP
- Use ping, ipconfig, nslookup commands
- Troubleshoot printer and peripheral issues
- Describe MFA types and common failures
- Explain RBAC and least privilege

---

## Further Reading

- Microsoft Windows documentation
- Apple macOS User Guide
- Linux man pages and tutorials
- Network troubleshooting guides
- Application-specific training materials
