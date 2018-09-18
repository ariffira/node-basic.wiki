# Sending mail by nodemailer

install: `npm install nodemailer --save`

include:

```
//nodemailer includes
const nodemailer = require("nodemailer");
```

Set up youir transport service who will carry your email. Here i am using gmail.

**Step 01: Set transporter**

```
