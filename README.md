# Planet eStream plugin for the TinyMCE editor

Adds a Planet eStream button to the TinyMCE editor in Moodle. Users can search their Planet eStream
media library, upload or record new content, and insert it into any Moodle text area without
leaving the page.

Requires Moodle 4.5 or later. This plugin alone needs only Moodle 4.3, but `filter_estreamauth`
uses the class-based filter API added in Moodle 4.5, so the set as a whole needs 4.5. For
Moodle 4.2 and earlier, use the legacy `atto_planetestream` plugin instead.

## Upgrading: certificate verification is now enabled

This release validates the TLS certificate presented by your Planet eStream server. Verification
is on by default.

**Who is affected.** Only sites whose Planet eStream server uses a certificate issued by an
internal or private certificate authority, or a self-signed certificate. Sites using a publicly
trusted certificate are unaffected and need to do nothing.

**Symptom.** Users are asked to sign in to Planet eStream when they open the editor button, and
inserted media does not load.

**How to resolve it.**

1. Place your certificate authority bundle, in PEM format, on the **Moodle** server.
2. Go to *Site administration > Plugins > Assignment submission plugins > Planet eStream*.
3. Set **Custom CA bundle** to the absolute path of that file.
4. Leave **Verify the Planet eStream TLS certificate** ticked.

The path must exist and be readable by the web server, otherwise Planet eStream requests will
fail. Both plugins read these settings from the assignment submission plugin, so configuring them
once covers both.

Turning verification off restores the previous behaviour. The connection is still encrypted, but
Moodle can no longer tell whether it is talking to your Planet eStream server or to something
impersonating it, so usernames or email addresses and IP addresses can be read or altered by
anyone able to intercept the connection. Use the CA bundle instead.

## Also in this release

Connection problems are now reported in the Moodle debugging output rather than failing silently.

## Requirements

- Moodle 4.5 or later (see above)
- A Planet eStream installation. The assignment submission plugin this one depends on states
  Planet eStream 5.66 or later.
- `assignsubmission_estream` 2026120900 or later. Moodle will not install this plugin without it.
  It also supplies the Planet eStream URL and certificate settings.
- `filter_planetestream`, used to render content created with the older Atto plugin.
- `filter_estreamauth`, installed and switched on.

## filter_estreamauth is required

`filter_estreamauth` identifies the user viewing embedded Planet eStream content. Install it and
switch it on under *Site administration > Plugins > Filters > Manage filters*, positioned below
"Multimedia plugins".

If it is missing or switched off, embedded content asks every user to sign in to Planet eStream.

## Installation

1. Install `assignsubmission_estream` first and configure the Planet eStream URL.
2. Install `filter_estreamauth` and switch it on.
3. Install this plugin, either by copying it to `lib/editor/tiny/plugins/estream` or through
   *Site administration > Plugins > Install plugins*.
4. Visit *Site administration > Notifications* to complete the upgrade.

## Configuration

This plugin has no settings of its own. It reads the Planet eStream URL, certificate settings and
identity settings from `assignsubmission_estream`.

## What it inserts

| Context | Inserted |
|---|---|
| Assignment submission | A link to the item, opening in a new tab |
| Everywhere else | An embedded player |

## Copyright and support

Copyright Uniguest. Licensed under the GNU GPL v3 or later.

For installation, configuration and usage instructions, refer to the Help Documentation within
your Planet eStream website.
