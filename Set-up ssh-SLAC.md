# SLAC
## Compute-access
In order to get compute access to SLAC you need to have a SLAC account. 
First you need to get an invitation from the host for LDMX, it's Timothy Nelson.
You then apply for a SLAC account by filling out the form at: https://register.tractionguest.com/i/....
This is probably a unique address for each user, so you need to get it from the host. 
After that you should receive a QR code to your email, which you can use when entering the SLAC building. 
Then follow several steps to get your account activated. But in the end you get a SLAC account and SLAC ID number.
Then you have to apply for Unix access to the SLAC cluster.
Go to the following link: 'https://slacprod.servicenowservices.com/it_services?id=sc_home' you might need to login with your SLAC account. Then click on 'Account & Access' and then 'SLAC Computer Access Request'. For "Account Type" select 'Activate Directory (Windows) and Heimdal (Unix)' and for 'Request Type' select 'New Individual Account'. Then fill out the form and submit it. You should get an email when your account is activated. 
You will then receive an email "TAKE ACTION ASAP - Secure: SLAC Unix Account Created - RITMxxxxxx" with a link. There you have to set a temporary password and after that you  can access the instructions for accessing Unix.

TAKE ACTION ASAP - Secure: SLAC Unix Account Created - RITMxxxxxxx
From:	SLAC IT - Account Services
To:	your-email
Cc:	
Sent:	11/10/2026 5:56:52 PM
Hello Your Name,

SLAC Account Services has created a new Unix account for you. The username and temporary password have been provided below.
Prior to using this account, please change this password ASAP by using the following these instructions:
```bash
SSH to "jump.slac.stanford.edu" using your SLAC (AD/Windows) account
```
but really:
```bash
your@local-host:~$ ssh <your_slac_username>@jump.slac.stanford.edu # Username are typically first letter in first name together with last name

```
You also need an S3DF account to access the SLAC cluster. You can apply for an S3DF account at: 'https://s3df.slac.stanford.edu/#/' and then click on 'Accounts' and then "Getting a SLAC Account (new S3DF users)" going to the site:
'https://coact.slac.stanford.edu/'
And then you fill out the form and submit it. 

Once you have a terminal prompt on "centos7", run the command:

/usr/local/bin/password
and follow the prompts to reset your password.

and then you can login to the SLAC cluster with your SLAC account.

```bash
your@local-host:~$ ssh <your_slac_username>@jump.slac.stanford.edu # Username are typically first letter in first name together with last name
(<your_slac_username>@jump.slac.stanford.edu) Password: <your_slac_password>
```
then two-steps verification is needed such:
```bash
(<your_slac_username>@jump.slac.stanford.edu) Duo two-factor login for halin #halin is my username at SLAC

Enter a passcode or select one of the following options:

1. Duo Push to +XX XX XXX XX XX
2. SMS passcodes to +XX XX XXX XX XX

Passcode or option (1-2): 2
(halin@jump.slac.stanford.edu) New SMS passcodes sent.
Duo two-factor login for <your_slac_username>

Enter a passcode or select one of the following options:

1. Duo Push to +XX XX XXX X5 
2. SMS passcodes to +XX XX XXX X5 19 (next code starts with: 1)

Passcode or option (1-2): 1046026

```
## s3df
How to login to s3df given that you have a SLAC account and s3df account/access.

```bash
ssh <your_slac_username>@s3dflogin.slac.stanford.edu
```
To get to the server where the ESA26 cosmic test lives you have ssh further
```bash
[<your_slac_username>@sdflogin001 ~]$ ssh tflogin

```
and then:
```bash
[<your_slac_username>@testfac-srv01 ~]$ ssh srv-esa-nw01 

```
A convenient way of doing this is to create a config file that helps you with the proxy jumping between servers but also prevents you from typing in the password many times:
```bash
Host s3dflogin  # Starts a block and defines the nickname you type. 
    HostName s3dflogin.slac.stanford.edu # The real address SSH connects to. 
    User <your_slac_username> # Your username on that machine. If not provided it will use your local username
    ControlMaster auto # Lets the first connection stay open and be reused. This means you don't need to create a new ssh connection when starting a new terminal.
    ControlPath ~/.ssh/cm-%C # Sets where the shared connection's socket is saved, so each later SSH session is told where to find that live connection and reuse it instead of logging in again.
    ControlPersist 2h # Keeps the master connection alive for 2 hours after you stop using it. This is what spares you a fresh Duo prompt on every new window.
    ServerAliveInterval 30 # Sends a tiny keepalive every 30 seconds
    ServerAliveCountMax 3 # Gives up after 3 unanswered keepalives


Host tflogin
    HostName tflogin
    User halin
    ProxyJump s3dflogin # Opens the TCP connection through s3dflogin first, then speaks SSH to tflogin inside that tunnel. SSH never connects to tflogin directly
    IdentityFile ~/.ssh/id_ed25519 # Says which key file to try for this host.
    IdentitiesOnly yes # Offers only that key, not every key the agent holds. Without it, sshd disconnects with "too many authentication failures" once it has been shown five keys.

Host srv-esa
    HostName srv-esa-nw01
    User halin
    ProxyJump tflogin # The real hostname, resolved on tflogin.
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
    ForwardX11 yes # Client-side equivalent of -X: asks the server to tunnel X11 apps back to your screen.


```
Good practice is to set the config file such that only you can use it:
```bash
chmod 600 ~/.ssh/config
stat -c '%a %n' ~/.ssh/config        # expect: 600 ~/.ssh/config

```





