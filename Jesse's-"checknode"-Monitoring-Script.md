*Required binary packages: jq, ssmtp

# Instructions to get the "checknode" script working:

First we need to install and setup SSMTP, which allows you to use your Gmail account to send email from the Linux command line. This also eliminates the need to have a full MTA (Message Transfer Agent) installed on the server. If you already have an MTA installed, you will want to use that instead of SSMTP.

By default, Ubuntu does not have an MTA installed, so if you never set one up, proceed with the following SSMTP installation:

1. Install "ssmtp" and "jq", a JSON parser needed for the script:
```bash
    sudo apt install ssmtp jq
```
2. Edit the ssmtp.conf to include your gmail account details:
```bash
    sudo nano /etc/ssmtp/ssmtp.conf
```
3. Make sure only the following lines are present in the file, change "user" and "password" to match your gmail account:

    root=user@gmail.com
    mailhub=smtp.gmail.com:587
    AuthUser=user@gmail.com
    AuthPass=password
    UseSTARTTLS=YES

4. Test that you can send mail from the command line (change "user" to match):

    echo "test" | ssmtp user@gmail.com

You should receive an email with no subject and "test" as the body. If, instead, you get an error like below, you will need to configure some things in your gmail settings to allow scripts to authenticate with your gmail account:

    ssmtp: Authorization failed (535 5.7.8  https://support.google.com/mail/?p=BadCredentials p47sm4360595eda.31 - gsmtp)

You can use the link provided in the error and follow the instructions. Each time you make a change in your gmail settings, try sending a message using the above command to see if the change you made worked. I had to do a few things in my Gmail settings before this worked. I can't pinpoint the exact step that worked, as I didn't test after each change.

Once you have SSMTP working correctly, we can get started on the "checknode" script and cronjob setup.

The very first thing you need to do is figure out the correct email address to use in order to text your phone number. Most, if not all, cellphone carriers have this ability. Here is a list of some common US carriers:

    https://20somethingfinance.com/how-to-send-text-messages-sms-via-email-for-free

For me, I use my phone number @vtest.com, example: 1234567890@vtext.com.

Once you have the correct email for your phone number and carrier, continue to the next section.

1) Let's create the "checkblock" script:

    nano checkblock

Paste the following block of text and modify the line 

