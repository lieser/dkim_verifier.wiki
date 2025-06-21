<!-- markdownlint-capture -->
<!-- markdownlint-disable ul-indent -->

- [General](#general)
    - [Why does the add-on need full, unrestricted access to Thunderbird?](#why-does-the-add-on-need-full-unrestricted-access-to-thunderbird)
    - [DKIM and mailing list](#dkim-and-mailing-list)
    - [All or almost all e-mails with DKIM signature are failing with the same error](#all-or-almost-all-e-mails-with-dkim-signature-are-failing-with-the-same-error)
    - [Does the add-on support multiple DKIM signatures?](#does-the-add-on-support-multiple-dkim-signatures)
    - [What does the result "Invalid (E-Mail was modified)" mean?](#what-does-the-result-invalid-e-mail-was-modified-mean)
    - [What does the result "Invalid (Signature is wrong)" mean?](#what-does-the-result-invalid-signature-is-wrong-mean)
    - [The add-on gives the warning `Selector tag is ill-formed`](#the-add-on-gives-the-warning-selector-tag-is-ill-formed)
- [DNS](#dns)
    - [The first verification after Thunderbird start takes more than 10 sec](#the-first-verification-after-thunderbird-start-takes-more-than-10-sec)
    - [DNSSEC does not work](#dnssec-does-not-work)
- [Policy](#policy)
    - [The add-on incorrectly says that en e-mail should be signed](#the-add-on-incorrectly-says-that-en-e-mail-should-be-signed)
          - [1. A sign rule says the e-mail should be signed](#1-a-sign-rule-says-the-e-mail-should-be-signed)
          - [2. `Use DMARC to heuristically determinate if an e-mail should be signed` is enabled](#2-use-dmarc-to-heuristically-determinate-if-an-e-mail-should-be-signed-is-enabled)
- [Linux](#linux)
    - [\[Linux\] Verification fails with `No key found in DNS server`](#linux-verification-fails-with-no-key-found-in-dns-server)

<!-- markdownlint-restore -->

# General

### Why does the add-on need full, unrestricted access to Thunderbird?

Thunderbird's MailExtension (also called WebExtension) only provide a limited API,
which is not sufficient for this add-on.
The add-on therefore needs some privileged code (so called *experiments*) to add the missing functionality.

The current things done via the privileged code are:

- extending the header to show the DKIM result
- DNS queries
- getting access to the settings from older add-on versions
  - Only in versions of the add-on prior to 6.0.0.
- storing the DKIM result for a mail
- calling some Thunderbird internal utility code

Note that add-ons published via [addons.thunderbird.net](https://addons.thunderbird.net/) (ATN)
that have unrestricted access are subject to human review.

Note that extensions in older Thunderbird versions (before 78) were always running as privileged code.

See also <https://support.mozilla.org/en-US/kb/permission-request-messages-thunderbird-extensions#w_have-full-unrestricted-access-to-thunderbird-and-your-computer>

### DKIM and mailing list

Most mailing list are breaking DKIM signatures by editing the subject or adding a footer.
You can hide the DKIM header for this e-mails by adding a sign rule (more about it [here](./Sign-rules#hide-invalid-signatures-from-e-mails-received-through-a-mailing-list)).

### All or almost all e-mails with DKIM signature are failing with the same error

Besides a bug, it may also be your mail provider, altering the incoming e-mails,
for example by changing the encoding of the e-mail.
Known mail provider/server to do so:

- Outlook.com / Hotmail / Office365 / Microsoft SMTP Server
- Verizon (USA)
- Sendmail (for `text/plain` if specified by the F=9 delivery agent flag, see `5.4.  M -- Define Mailer`
  in the Sendmail [Installation and Operation Guide](https://www.sendmail.com/pdfs/open_source/installation_and_op_guide.pdf))
- Postfix if a line is to long (see [smtp_line_length_limit](http://www.postfix.org/postconf.5.html#smtp_line_length_limit)
   option and <https://tools.ietf.org/html/rfc5321#section-4.5.3.1.6>)
  - Senders known to sometimes exceed the default limit:
    - Steam
  - Mail providers that are known to be affected by this:
    - Posteo
- ProtonMail Bridge

In case the receiving server is altering incoming e-mails,
[enabling the reading of the Authentication-Results header](https://github.com/lieser/dkim_verifier/wiki/Options#read-authentication-results-header)
instead of a client side verification may be an option for you.

> [!NOTE]
> Note for Outlook:
>
> Unfortunately Outlook writes the Authentication-Results header in an invalid format.
> You will also need to enabled the [reading of non RFC compliant Authentication-Results header](https://github.com/lieser/dkim_verifier/wiki/Options#try-to-read-non-rfc-compliant-authentication-results-header).

> [!TIP]
> If you have also accounts from different providers in Thunderbird that work without a problem,
> keep in mind that the verification can also be disabled on an per account basis (<https://github.com/lieser/dkim_verifier/wiki/Account-Options>).

If you are not certain that the problem is caused by the mail provider,
please report the issue and send some of the invalid e-mails as saved .eml files to <lieser+dkim@posteo.net>,
so I can try to find out what the problem is.
If you don't have such an e-mail without personal information that you don't want me to see,
I could also first send you a signed e-mail.

### Does the add-on support multiple DKIM signatures?

The add-on does verify all DKIM signatures, but because of space considerations,
only shows the result of one of the signatures in the DKIM header and tooltips.

The signature to be shown is determined by the following criteria:

1. The overall result of the verification (valid / temporary error / permanent error)

2. Whether there exist warnings for a valid signature

3. Whether the From address is in the SDID or the List-ID is in the SDID

The add-on also has a details view of the DKIM signatures in the DKIM button pop-up.
The details view will show all DKIM signatures in the e-mail.

### What does the result "Invalid (E-Mail was modified)" mean?

The error `E-Mail was modified` means the body of the e-mail was modified.

Note that at this point the verification will stop.
The signed headers will not be checked, and can also not be trusted!

> [!TIP]
> In the [debug log](https://github.com/lieser/dkim_verifier/wiki/Debug#view-error-and-debug-messages)
> this error is reported as a `DKIM_SIGERROR_CORRUPT_BH` error.
> You can look for that if you are using a different language than than English and are unsure if
> the translation matches this error.

### What does the result "Invalid (Signature is wrong)" mean?

The error `Signature is wrong` means the body is the same as the signature claims.
But the verification of the DKIM signature then failed.

The signature verification can fail because:

- One of the signed headers was modified.
- The DKIM signature itself was modified.
- The sender changed the DKIM key since sending the e-mail.

> [!NOTE]
> This error does **not** mean the body can be trusted!
> A malicious attacker could have modified the body hash in the DKIM signature.
>
> If you are however only investigating why the DKIM signature failed,
> and assume the changed done were not malicious,
> this strongly hints to a problem with the signed headers.

> [!TIP]
> In the [debug log](https://github.com/lieser/dkim_verifier/wiki/Debug#view-error-and-debug-messages)
> this error is reported as a `DKIM_SIGERROR_BADSIG` error.
> You can look for that if you are using a different language than than English and are unsure if
> the translation matches this error.

### The add-on gives the warning `Selector tag is ill-formed`

The selector (the `s=...` tag in the DKIM signature) probably contains an underscore.
This is not allowed by the DKIM specification.
More information on why is available in the [issue 137](https://github.com/lieser/dkim_verifier/issues/137#issuecomment-455908932).

As this does not have a security impact, the add-on still accepts underscores in selectors,
and only gives a waring.
The warning can be disabled by the [`Treat ill-formed AUID tag as`](https://github.com/lieser/dkim_verifier/wiki/Options#treat-ill-formed-selector-tag-as)
advanced option of the add-on.

# DNS

### The first verification after Thunderbird start takes more than 10 sec

The add-on probably fails to connect to the first DNS server.
Disable the loading of DNS servers from the OS configuration (this are tried first)
and only include in the "DNS name server" field working DNS servers.
More info about the DNS options can be found [here](./DNS).

### DNSSEC does not work

Make sure you are using the [libunbound](./DNS#libunbound) resolver.
The default [JavaScript DNS library](./DNS#javascript-dns-library) does not support DNSSEC.
More info about the DNS options can be found [here](./DNS).

# Policy

### The add-on incorrectly says that en e-mail should be signed

There are two possible causes for this.

###### 1. A [sign rule](./Sign-rules) says the e-mail should be signed

Search in the "Signers rules" and "Default signers rules" for the responsible rule.
If the rule is in "Signers rules" either modify or remove it.
If the rule is in "Default signers rules" please report it.
Until this is fixed in the default rules you can either create a custom rule
overwriting the responsible default one (example [here](./Sign-rules#disable-should-be-signed-by--error))
or disable the usage of the default rules completely.

###### 2. `Use DMARC to heuristically determinate if an e-mail should be signed` is enabled

As this is only a heuristic it can produce false result.
If you encounter such a false result create a custom [sign rule](./Sign-rules) for the problematic domain
explicitly saying e-mails from the domain do not have to be necessarily signed (example [here](./Sign-rules#disable-should-be-signed-by--error)).

# Linux

### [Linux] Verification fails with `No key found in DNS server`

In some cases there is a problem with the local DNS forwarder "dnsmasq" returning no result even if the key exists.
Disable the loading of DNS servers from the OS configuration to use a different DNS server.
More info about the DNS options can be found [here](./DNS).
