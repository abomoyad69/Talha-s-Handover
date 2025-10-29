# Common Recurring Issues

These are some problems that happen most often in any survey:

## Upload Sample Issues
Usually when there is something urgent that needs to be uploaded you can ask the DB team to do it, other than that you could debug the code at tDesigner backend.

Quick things to clarify before debugging:
- Check the Excel if it's in correct format and saved as utf-8 not some other character encoding standard
- Check the excel if the types are correctly assigned to each column
- Check the order of the columns and most important their names, for reference you can download the template at the upload sample page and check the correct order 
- If all above checked, you can start your process and debug it at the backend

## Email Sending Issues
Usually, this issue is related to the SMTP server's security rules. For internal SMTP setups, the connection often doesn't require authentication — just the server's IP and port (typically port 25) are enough, since it relies on a relay server-to-server trust configuration, Clients sometimes change without telling.

If the issue persists, you can debug by checking whether the connection pool is being reached in the code. In some cases, the SMTP server might respond with a "message sent" status even if the email isn't immediately delivered. This is normal — the message is placed in the SMTP queue, and delivery will occur after the server's cool-down or retry interval.

## Survey Submission Issues
Sometimes this might happen because of a lock at the database or when the survey designer adds a question after the generation which is found at the metadata but not at the actual table so the tables needs to altered to take the new columns, a DB attention is required here.


