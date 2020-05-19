# Structure of Directory

Within the `tms/config/` directory containing the configuration files the following items have to be present:

- `production.yml`: YAML file containing the general configuration for the server.
- `html/`: Directory containing the HTML template files (see below).

Those files can be provided through a docker volume. See the [installation guide][installation-doc] for more information.

Every [release][releases] contains either a link to the current sample configuration or a sample configuration itself. If it contains the later, the server configuration might need an update according to the _Configuration_ section of the release.

# Options

The configuration object is of type `ApplicationConfiguration`.

## `ApplicationConfiguration`

| Option           | Required / Default | Description                                                                                                                                                                                                                                                            |
| ---------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sessionTimeout` | _Default: 120_     | `Number` - The time of inactivity in **minutes** after which the session of the user times out and he/she must log in again.                                                                                                                                           |
| `prefix`         | _(optional)_       | `String` - Prefix of the root path the application is hosted on. If the application is hosted on the root path this setting must be omitted. Otherwise it has to be set to the prefix (ie. for the path `https://example.org/foo` this setting has to be set to `foo`) |
| `database`       | **Required**       | `DatabaseConfiguration` - Configuration of the database. See below for more information.                                                                                                                                                                               |
| `mailing`        | **Required**       | `MailingConfiguration` - Configuration for _nodemailer_. See below for more information. It is required if the "mailing credentials" features wants to be used. _Please note: If it is not provided the mailing service will throw an Error and a 500 is returned._    |

## `DatabaseConfiguration`

The following table contains the options available for the database configuration, a short description and their default value (if they are optional).

| Option        | Required / Default                                             | Description                                                                                                                                                                                                                                                                                                                  |
| ------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `databaseURL` | **Required**                                                   | `String` - The URL which resolves to the database and the desired collection. Must be a MongoDB URL. _Please note: Databases other than MongoDB might work if they are compatible to mongoose. However they are not tested and officially supported._                                                                        |
| `maxRetries`  | _Default: 2_                                                   |                                                                                                                                                                                                                                                                                                                              | `Number` - Configures how often the server tries to establish a connection to the database while **starting** the server. If there is no connection after the maximum amount of retries the server is stopped with an error code. _Please note: Any try to connect can take up to 30s._ |
| `config`      | _Default: `{useNewUrlParser: true, useUnifiedTopology: true}`_ | `ConnectionOptions` - The `auth` property will not be respected. To set authentication details one must use the corresponding[environment variables][environment-config] Further configuration options provided to the MongoDB connection. For more information see the [mongoose documentation][mongoose-createconnection]. |

## mailing

The following table contains the options available for the mailing configuration, a short description and their default value (if they are optional).
| Option | Required / Default | Description |
| --- | --- | --- |
| `testingMode` | _Default: `false`_ | `Boolean` - If enabled the mailing service will use the [ethereal][ethereal] service. This way emails are not actually send to the recipient but only the ethereal servers. _Please note: The email address of the recipient is still being submitted. Testing should therefore be done with non-real emails._ |
| `host` | _Default: 'localhost'_ | Hostname of the IP address of the mail server. |
| `port` | _Default: 597 or 465_ | Port used by the mail server. The default depends on the `secure` setting. |
| `secure` | _Default: false_ | If enabled TLS is used to connect to the server. |
|`auth`| _Default: `{ type: 'login' }`_ | The object containing the authentication information. For more information see the [authentication section][nodemailer-authentication] in the nodemailer documentation. |
| _Others_ | _For defaults see nodemailer_ | Other configuration options. For more information see the [nodemailer documentation][nodemailer-config] |

# HTML Templates

The Tutor-Management-System can generate various PDFs. These can be configured using the following templates. The templates must be inside an `html/` folder inside the `config` folder. All templates use HTML and variables which will get substituted by the corresponding value on PDF generation. The later must be enclosed by `{{ }}`. Every template section contains a description on it's usage, the variables used inside and an example. Please note that the templates do NOT need a `<body>` or `<head>` because they will be inserted into a body during PDF generation.

## Attendance Template

**Filename: `attendance.html`**

This template gets used on the creation of a PDF containing a list of students of a tutorial. On this list students can leave their signature if they are present.

| Variable         | Description                                                                                                                                                                 |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `tutorialSlot`   | The slot of the tutorial which belongs to the sheet.                                                                                                                        |
| `date, <format>` | Date to which the attendance list belongs. Takes in the format after a comma. For more infomration on supported formats see the [luxon documentation][luxon-format-tokens]. |
| `tutorName`      | Name of the tutor in the format `<lastname>, <firstname>`.                                                                                                                  |
| `students`       | The actual table containing the students in the first column and an empty second column for the signature.                                                                  |

<details>
  <summary>Example</summary>

    <h3 style="text-align: center">List of Attendances</h3>

    <div style="display: flex; width: 100%;">
      <span>Tutorial: {{ tutorialSlot }}</span>
      <span style="margin-left: auto; float: right;">Datum: {{date, MM/dd/yyyy}}</span>
    </div>

    <div style=" margin-bottom: 16px;">
      <span>Tutor: {{ tutorName }}</span>
    </div>

    <table>
      <thead>
        <tr>
          <th>Name</th>
          <th>Signature</th>
        </tr>
      </thead>
      <tbody>{{students}}</tbody>
    </table>

</details>

## Credentials Template

**Filename: `credentials.html`**

| Variable      | Description                                                                                                                                                |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `credentials` | Table rows containing the credentials for each user (with temporary password). Each row contains three columns: 'Name of user', 'Username' and 'Password'. |

<details>
  <summary>Example</summary>

    <h3 style="text-align: center">Credentials</h3>

    <table>
      <style scoped>
        td {
          padding: 0.5em 1em;
          font-family: 'Courier New', Courier, monospace;
          line-height: 200%;
        }
      </style>

      <thead>
        <tr>
          <th>Name</th>
          <th>Username</th>
          <th>Password</th>
        </tr>
      </thead>
      <tbody>
        {{ credentials }}
      </tbody>
    </table>

</details>

## Mail template

**Filename: `mail.html`**

This template is being used for the mails containing the credentials. The following variables will be substituted with their actual values by the server on sending the mails. All variables have to be enclosed with `{{ }}`.

| Variable   | Description                                |
| ---------- | ------------------------------------------ |
| `name`     | Name of the user which gets the email.     |
| `username` | Username of the user which gets the email. |
| `password` | Password of the user which gets the email. |

Here is an example of such a template containing the substitute variables.

<details>
  <summary>Example template</summary>

    Hello {{name}},\n
    \n
    these are your credentials to the Tutor-Management-System:\n
    \n
    Username: {{username}}\n
    Password: {{password}}\n
    \n
    Please remember to change your password on the first login  as prompted.\n
    \n
    Best regards\n
    TMS Admin

</details>

## Scheinexam Results Template

**Filename: `scheinexam.html`**

| Variable                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `statuses, <textObject>` | Generated table rows (2 columns: 'matriculation no', 'passed / not passed') for all students. The inner object is optional but, if present, must be valid JSON. If provided one can customize the text for 'passed'/'not passed'/'not attended' (`passed` for 'passed', `notPassed` for 'Not passed', `notAttended` for 'Not attended'). If it's not provided the literal strings 'Passed'/'Not passed'/'Not attended' will be used. |

<details>
  <summary>Example</summary>

    <h3 style="text-align: center">Scheinexam No {{ scheinExamNo }}</h3>

    <table>
      <style scoped>
        td {
          padding: 0.5em 1em;
          font-family: 'Courier New', Courier, monospace;
        }
      </style>

      <thead>
        <tr>
          <th>Matriculation number</th>
          <th>Passed / Not passed</th>
        </tr>
      </thead>
      <tbody>
        {{ statuses, { "passed": "Passed", "notPassed": "Not Passed", "notAttended": "Not Present"
        } }}
      </tbody>
    </table>

</details>

## Scheinstatus Results Template

**Filename: `scheinstatus.html`**

| Variable                | Description                                                                                                                                                                                                                                                                                                                       |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `statuses, <textArray>` | Generated table rows (2 columns: 'matriculation no', 'achieved / not achieved') for all students. The array is optional but if provided one can customize the text for 'achieved'/'not achieved' (first entry for 'achieved', second entry for 'not achieved'). If it's not provided the literal strings 'yes'/'no' will be used. |

<details>
  <summary>Example</summary>

    <h3 style="text-align: center">Schein List</h3>

    <table>
      <style scoped>
        td {
          padding: 0.5em 1em;
          font-family: 'Courier New', Courier, monospace;
        }
      </style>

      <thead>
        <tr>
          <th>Matriculation number</th>
          <th>Achieved / Not Achieved</th>
        </tr>
      </thead>
      <tbody>
        {{ statuses, [Achieved, Not Achieved] }}
      </tbody>
    </table>

</details>

# Environment Variables

All of the following environment variables are **required** unless stated otherwise.

<!-- References to links -->

| Variable           | Description                                                                                                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TMS_MONGODB_USER` | `String` - Username to log into the mongoDB.                                                                                                                                             |
| `TMS_MONGODB_PW`   | `String` - Password to log into the mongoDB.                                                                                                                                             |
| `TMS_SECRET`       | `String` - Secret to encrypt sensitive fields in the documents in the DB (ie names of users, ...). This secret should be created like a _secure password_ (no easy to guess words, ...). |

[installation-doc]: https://github.com/Dudrie/Tutor-Management-System/wiki/Installation
[releases]: https://github.com/Dudrie/Tutor-Management-System/releases
[mongoose-createconnection]: https://mongoosejs.com/docs/connections.html
[ethereal]: https://ethereal.email/
[nodemailer-config]: https://nodemailer.com/smtp/
[nodemailer-authentication]: https://nodemailer.com/smtp/#authentication
[luxon-format-tokens]: https://moment.github.io/luxon/docs/manual/formatting.html#table-of-tokens
[environment-config]: https://github.com/Dudrie/Tutor-Management-System/wiki/Configuration#environment-variables
