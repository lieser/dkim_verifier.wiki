A description of the available DKIM Verifier options.
A description of the account specific Options can be found [here](./Account-Options).

# General

### Verify DKIM signatures

If enabled the add-on verifies the DKIM signatures.
This option does not affect the reading of the Authentication-Results header.

In the account specific options, this behavior can be [changed for each account](./Account-Options#verify-dkim-signatures).

_Option available since version 1.5.0._

### Caching of the DKIM keys

Set whether DKIM keys should be cached.
Available options:

- `Don't store DKIM keys`
- `Store DKIM keys`
- `Store DKIM keys and compare them with the current key`

If storing is enabled the stored keys can be viewed by pressing the `DKIM keys` button.
There keys can also be deleted or changed.

> [!IMPORTANT]
> Sadly a few domains are changing DKIM keys while keeping the same selector.
> With the caching of DKIM keys this can result in the add-on incorrectly reporting invalid DKIM signatures.
>
> See below for an easy way to update a cached DKIM key,
> which you may want to do after the add-on reports an invalid DKIM signature.

To update the used DKIM key of the currently viewed e-mail select `Update DKIM key`
in the pop-up of the DKIM button in the e-mail header.
This is useful in case the domain changed the DKIM key while reusing the same selector.

_Versions before 4.x stored the keys in the dkimKey.sqlite SQLite database in the profile directory._

### Save result of the verification

If enabled the results of the verification is saved.

The saved result of the currently viewed e-mail can be updated by selecting `Reverify DKIM signature`
in the pop-up of the DKIM button in the e-mail header.

### Read Authentication-Results header

If enabled the add-on first tries to read the DKIM, [SPF](https://en.wikipedia.org/wiki/Sender_Policy_Framework),
[DMARC](https://en.wikipedia.org/wiki/DMARC) and [Brand Indicators for Message Identification (BIMI)](https://en.wikipedia.org/wiki/Brand_Indicators_for_Message_Identification)
results from the [Authentication-Results header](https://en.wikipedia.org/wiki/Email_authentication#Authentication-Results)
instead of verifying the DKIM signature.

In the account specific options, this behavior can be [changed for each account](./Account-Options#read-authentication-results-header).
It is also possible to [only trust specific servers](./Account-Options#trusted-authentication-servers).

![DKIM header with SPF and DMARC result](images/header_arh.png)

> [!CAUTION]
> If you enable reading of the Authentication-Results header globally,
> make sure all mail servers you have configured are writing the header!
> Otherwise attackers could inject malicious results for servers not supporting
> the Authentication-Results header.
>
> More information about which Authentication-Results header are trusted can be found
> in the description of the account specific options.

_Option available since version 1.3.0 (prior to 1.4.0 in Advanced)._

# DNS

DNS specific options. More Information can be found in [DNS Options](./DNS).

# Policy

### Check if e-mail should be signed

Enable this if the add-on should try to determine based on [sign rules](./Sign-rules)
whether an e-mail should be signed.

#### Use default rules

If enabled the default [sign rules](./Sign-rules) are used in addition to the ones created by the user.

#### Automatically add rules based on viewed DKIM signed e-mails

If this is enabled the add-on adds a [sign rule](./Sign-rules) for every viewed e-mail
with a valid DKIM signature for which no [sign rule](./Sign-rules) yet exist.

##### Only if the From address is in the SDID

If this is enabled [sign rules](./Sign-rules) are only automatically added if the From address is
in the SDID.

_Option available since version 1.1.0._

##### Reach of automatically added sign rules

Select which addresses the automatically added [sign rule](./Sign-rules) should affect.

Available options (example for an e-mail from _from<span></span>@subdomain.example.com_):

- `for From address` effects only e-mails from _from<span></span>@subdomain.example.com_
- `for subdomain` effects all e-mails from _subdomain.example.com_
- `for base domain` effects all e-mails from _example.com_

_Option available since version 1.1.0._

#### Allow also subdomains of the SDIDs

If enabled, the SDID in the DKIM signature must not be exactly the same as the one specified
in the [sign rule](./Sign-rules), but can also be a subdomain.

_Option available since version 1.2.0._

#### Treat wrong SDID as a warning instead of an error

Normally a SDID different from the one specified in the matched [sign rule](./Sign-rules)
results in an invalid DKIM signature.
Enable this it should be treated as a warning instead.

#### Use DMARC to heuristically determine if an e-mail should be signed

If this is enabled and no matching [sign rule](./Sign-rules) was found for an e-mail,
the add-on tries to determine if the e-mail should be signed based on [DMARC](https://en.wikipedia.org/wiki/DMARC).
As this uses [DMARC](https://en.wikipedia.org/wiki/DMARC) in a non standard conform way
the result may not always be right.

It works in the following way:
If a valid [DMARC](https://en.wikipedia.org/wiki/DMARC) entry is found for the domain or base domain
of the From address of the e-mail the e-mail is marked as should be signed.
`extensions.dkim_verifier.policy.DMARC.shouldBeSigned.neededPolicy` can be set to `none`, `quarantine`
or `reject`.
If set to `quarantine` the e-mail is only marked as should be signed if the domain specifies in [DMARC](https://en.wikipedia.org/wiki/DMARC)
that invalid e-mails should be flagged as suspicious or be rejected,
with `reject` only if they should be rejected.
With the default `none` the e-mail is always marked as should be signed if a
[DMARC](https://en.wikipedia.org/wiki/DMARC) entry was found.

_Option available since version 1.1.0._

#### "Signers rules" and "Default signers rules" button

By pressing the `Signers rules` or `Default signers rules` button the user specific and the default
[sign rules](./Sign-rules) can be viewed.
At the `Signers rules` button the user specific [sign rules](./Sign-rules) can also be added,
modified or deleted.

### Warn about unsigned headers that are recommended to be signed

This options warns about headers that are unsigned but are either shown directly,
affect how the body of the e-mail is shown or affect how Thunderbird behaves.

- `relaxed mode`: Will try to avoid showing warnings and only require the most important headers to be signed.
- `recommended mode`: Enforce signing of relevant headers without showing to many warnings.
- `strict mode`: Enforce signing of all relevant headers.

Note that besides the From header the DKIM standard itself does not require any other header to be signed.

_Option available since version 5.1.0._

# Display

With this options it can be specified how the result for the DKIM signature should be shown.
More Information can be found in [Display Options](./Display-Options).

# Advanced

### Enable debugging

If enabled not only errors but debugging information too is shown in the Error Console.
Details about the available debug options can be found [here](./Debug).

### Show detailed error reasons

Show more detailed error reasons for why a signature verification failed. This can be very technical,
so a deeper knowledge of the DKIM standard is required to understand them.

_Option available since version 1.4.0._

### Still verify the signature, if a domain is only testing DKIM

Normally an e-mail signed by a domain which is only testing DKIM is treated as not being signed.
Only if this is enabled will the DKIM signature be verified and the result shown.
A warning will be added if the domain is testing DKIM.

### Indicate successful DNSSEC validation with a lock after the SDID

If the DKIM key was successfully validated by DNSSEC, a Lock is shown after the SDID.
This only works if the selected DNS resolver supports [DNSSEC](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions).

![Image of Lock after the SDID](images/header_dnssecLock.png)

_Option available since version 1.6.0._

### Reading the Authentication-Results header replaces the add-ons verification

If disabled, the result of the Authentication-Results header is shown in addition to
the DKIM verification result of the add-on.
Note that the reading of the Authentication-Results must be enabled separately.

![Image of add-ons result and Authentication-Results header shown alongside](images/header_arhNoReplace.png)

_Option available since version 1.6.0._

### Try to read non RFC compliant Authentication-Results header

If enabled, the following violations of the [RFC 7601](https://tools.ietf.org/html/rfc7601)
are ignored while parsing the Authentication-Results header:

- trailing `;` at the end of the header
- `/` in the `header.b` (or another) property, even if it is not in a *quoted-string*
- `:` in the `header.b` (or another) property, even if it is not in a *quoted-string* (_since version 5.4.0_)
- Violations done by Outlook (_since version 6.1.0_):
  - Missing authentication service identifier field (`authserv-id`).
  - `action=<...>` property name not being in the form of with a `<ptype>.<property>`.
  - Arbitrary (not registered) result keywords (_since version 6.2.0_).

_Option available since version 2.0.0._

### Treat ill-formed AUID tag as

Specify how an ill-formed AUID tag should be treated.
According to the [RFC 6376](http://tools.ietf.org/html/rfc6376) this is an error.
The default is `warning` because this is only a violation with small effect
and some legitimate DKIM signature are violating this.

### Treat ill-formed selector tag as

Specify how an ill-formed but still usable selector tag should be treated.
According to the [RFC 6376](http://tools.ietf.org/html/rfc6376) this is an error.
The default is `warning` because this is only a violation with small effect
and some legitimate DKIM signature are violating this.

_Option available since version 1.3.0._

### Treat DKIM key not signed by DNSSEC as

Specify how an DKIM key not not signed by [DNSSEC](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions)
should be treated.
This only works if the selected DNS resolver supports [DNSSEC](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions).

If the DKIM keys are stored they can be set to secure manually in the options or by selecting
`Mark DKIM key as secure` in the pop-up of the DKIM button in the e-mail headerr.

### Treat rsa-sha1 sign algorithm as

Specify how the usage of the `rsa-sha1` algorithm for signing is treated.
As [SHA-1](https://en.wikipedia.org/wiki/SHA-1) is no longer considered secure,
usage of `rsa-sha1` in DKIM was forbidden by the [RFC 8301](https://tools.ietf.org/html/rfc8301).

The default is `warning` only because `rsa-sha1` seems to be still widely used,
and **not** because this is not considered a security risk.

_Option available since version 2.1.0._

### Treat weak RSA keys (&lt;2048 bits) as

Specify how the usage of an RSA key with less than 2048 bits for signing is treated.
According to [RFC 8301](https://tools.ietf.org/html/rfc8301), keys should be at least 2048 bits.

Keys with less than 1024 bits will always be treated as an error.

The default is `nothing` only because 1024 bit keys seems to be still widely used,
and **not** because this key size is still recommended to use.

_Option available since version 2.2.0/3.1.0._
