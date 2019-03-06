Successful Log

'''
Mar  6 07:38:26 acbcbcb698f2 postfix/master[201]: daemon started -- version 3.3.0, configuration /etc/postfix
Mar  6 10:06:29 email-7787685967-trs4r postfix/smtpd[277]: warning: database /etc/aliases.db is older than source file /etc/aliases
Mar  6 10:06:29 email-7787685967-trs4r postfix/smtpd[277]: connect from unknown[10.1.5.154]
Mar  6 10:06:31 email-7787685967-trs4r postfix/smtpd[277]: 555BAA0DEF: client=unknown[10.1.5.154]
Mar  6 10:06:31 email-7787685967-trs4r postfix/cleanup[281]: 555BAA0DEF: message-id=<0b3de93537082c4815acd9326125f785@localhost>
Mar  6 10:06:32 email-7787685967-trs4r postfix/qmgr[128]: 555BAA0DEF: from=<test@copper.opensource.lk>, size=1416, nrcpt=1 (queue active)
Mar  6 10:06:33 email-7787685967-trs4r postfix/lmtp[282]: 555BAA0DEF: to=<test@copper.opensource.lk>, relay=mail.copper.opensource.lk[private/dovecot-lmtp], delay=2.3, delays=1/0.58/0.$
Mar  6 10:06:33 email-7787685967-trs4r postfix/qmgr[128]: 555BAA0DEF: removed
Mar  6 10:06:34 email-7787685967-trs4r postfix/smtpd[277]: disconnect from unknown[10.1.5.154] ehlo=1 mail=1 rcpt=1 data=1 quit=1 commands=5







Mar  6 10:13:22 email-7787685967-trs4r postfix/smtpd[304]: warning: database /etc/aliases.db is older than source file /etc/aliases
Mar  6 10:13:22 email-7787685967-trs4r postfix/smtpd[304]: connect from unknown[10.1.5.154]
Mar  6 10:13:22 email-7787685967-trs4r postfix/smtpd[304]: NOQUEUE: reject: RCPT from unknown[10.1.5.154]: 454 4.7.1 <tharanga.rajapaksha@gmail.com>: Relay access denied; from=<test@copper.opens$
Mar  6 10:13:22 email-7787685967-trs4r postfix/smtpd[304]: disconnect from unknown[10.1.5.154] ehlo=1 mail=1 rcpt=0/1 data=0/1 quit=1 commands=3/5



Sending mail with encryption and on port 587


# After 587 and encription eneabled

Mar  6 11:48:57 email-7787685967-trs4r postfix/postfix-script[1191]: refreshing the Postfix mail system
Mar  6 11:48:57 email-7787685967-trs4r postfix/master[123]: reload -- version 3.3.0, configuration /etc/postfix
Mar  6 11:49:06 email-7787685967-trs4r postfix/submission/smtpd[1196]: warning: database /etc/aliases.db is older than source file /etc/aliases
Mar  6 11:49:06 email-7787685967-trs4r postfix/submission/smtpd[1196]: connect from unknown[10.1.5.154]
Mar  6 11:49:07 email-7787685967-trs4r postfix/submission/smtpd[1196]: NOQUEUE: reject: RCPT from unknown[10.1.5.154]: 554 5.7.1 <unknown[10.1.5.154]>: Client host rejected: Access denied; from=<test$
Mar  6 11:49:07 email-7787685967-trs4r postfix/submission/smtpd[1196]: disconnect from unknown[10.1.5.154] 
ehlo=2 starttls=1 mail=1 rcpt=0/1 data=0/1 quit=1 commands=5/7





