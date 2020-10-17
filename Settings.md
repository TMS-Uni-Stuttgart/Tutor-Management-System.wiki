**⚠ The wiki got moved to a [new documentation](https://dudrie.github.io/Tutor-Management-System/docs/handbook/settings). The information you find here might be outdated or inaccurate.**

---

All settings descriped here are configurable by the administrator through a special page on the client.
One can configure those through the configuration file on the first setup, too, but it is not required to do so.

For a complete overview of all configuration options available see the [Configuration page][config-doc].

# Available settings

| Setting                  | Default    | Description                                                                                                                                                                                                         |
| ------------------------ | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `defaultTeamSize`        | `2`        | Size of a 'default team'. Teams are **not** validated against this constraint but the client uses it for Quality of Life adjustments.                                                                               |
| `canTutorExcuseStudents` | `false`    | Are tutors able to excuse their students? If this is `true` they can set the attendance state of their students to `excused`. If this is `false` only the administrator can set the attendance states to `excused`. |
| `mailingConfig`          | (optional) | Options for [nodemailer][nodemailer]. For more information see below.                                                                                                                                               |

## Mailing Configuration

The following table contains the options available for the mailing configuration, a short description and their default value (if they are optional).
| Option | Default | Description |
| --- | --- | --- |
| `host` | `'localhost'` | `string` - Hostname of the IP address of the mail server. |
| `port` | `587` | `number` - Port used by the mail server. The default depends on the `secure` setting. |
| `from` | `''` | `string` - Used as the sender of the mail. Must be either a valid email or a string with the form `{{name}} <{{email}}>` |
|`subject`|_No default_ | `string` - Subject of the emails containing the TMS credentials for the users. |
|`auth`| _No default_ | `{ user: string; pass: string }` - Object containing the authentication data for the mail server. _Please note: For now, OAuth is not supported._ |

<!-- | `testingMode` | _Default: `false`_ | `Boolean` - If enabled the mailing service will use the [ethereal][ethereal] service. This way emails are not actually send to the recipient but only the ethereal servers. _Please note: The email address of the recipient is still being submitted. Testing should therefore be done with non-real emails._ | -->
<!-- | `secure` | _Default: false_ | If enabled TLS is used to connect to the server. | -->
<!-- |`auth`| _Default: `{ type: 'login' }`_ | The object containing the authentication information. For more information see the [authentication section][nodemailer-authentication] in the nodemailer documentation. | -->
<!-- | _Others_ | _For defaults see nodemailer_ | Other configuration options. For more information see the [nodemailer documentation][nodemailer-config] | -->

[config-doc]: https://github.com/Dudrie/Tutor-Management-System/wiki/Configuration
[nodemailer]: https://nodemailer.com/
