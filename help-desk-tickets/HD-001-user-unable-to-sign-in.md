
# HD-001: User Unable to Sign In

## Ticket Information

- Ticket ID: HD-001
- Priority: High
- Category: Account / Login
- User: Sarah Wilson
- Username: swilson
- Workstation: PC01
- Domain: CORP
- Status: In Progress

## Issue Description

Sarah Wilson reports that she is unable to sign into her Windows 11 workstation using her domain credentials.

The user receives an error message when attempting to authenticate.

## Initial Troubleshooting

1. Confirm the workstation is powered on and connected to the lab network.
2. Verify that the domain controller DC01 is running.
3. Check the workstation's IP configuration using:

   ipconfig /all

4. Test connectivity to the domain controller:

   ping 192.168.50.10

5. Verify domain DNS resolution:

   nslookup corp.example.test

6. Check whether the domain controller can be located:

   nltest /dsgetdc:corp.example.test

## Root Cause

Pending investigation.

## Resolution

Pending investigation.

## Verification

Pending investigation.

## Skills Demonstrated

- Windows 11 troubleshooting
- Active Directory authentication
- DNS troubleshooting
- IPv4 network configuration
- Command-line diagnostics
- Technical documentation
