
# HD-001: User Unable to Sign In

## Ticket Information

- Ticket ID: HD-001
- Priority: High
- Category: Account / Login
- User: Sarah Wilson
- Username: swilson
- Workstation: PC01
- Domain: CORP
- Status: Closed - Successful domain authentication verified; original cause undetermined.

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

The initial login failure was investigated through network connectivity, DNS resolution, domain controller discovery, and secure channel verification.

All diagnostic tests completed successfully. The domain user account was subsequently able to authenticate successfully.

The initial login issue was not reproduced during final testing, so a definitive root cause could not be established.

## Resolution

Verified that the workstation could communicate with the domain controller and resolve the Active Directory domain.

Successfully authenticated to PC01 using the domain account CORP\swilson.

## Verification

Ping to DC01: Successful

DNS resolution: Successful

Domain controller discovery: Successful

Secure channel verification: Successful

Domain user authentication: Successful

Final Status

Resolved — Successful domain authentication verified.

## Skills Demonstrated

Active Directory authentication

Windows 11 troubleshooting

DNS troubleshooting

Network connectivity testing

Domain controller discovery

Secure channel verification

Technical documentation


## Supporting Screenshots

### 1. Network Connectivity Test
![Ping DC01](../screenshots/hd001-ping-dc01-success.png)

### 2. DNS Resolution
![DNS Lookup](../screenshots/hd001-dns-lookup-success.png)

### 3. Domain Controller Discovery
![Domain Controller Discovery](../screenshots/hd001-domain-controller-discovery-success.png)

### 4. Secure Channel Verification
![Secure Channel](../screenshots/hd001-domain-secure-channel-success.png)

### 5. Successful Domain Authentication
![Successful Login](../screenshots/hd001-successful-domain-user-login.png)

