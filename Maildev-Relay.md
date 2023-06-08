Create a maildev.js file in /maildev folder

const { exec } = require('child_process');

const command = `maildev --outgoing-host email-smtp.us-west-2.amazonaws.com \
                    --outgoing-secure \
                    --outgoing-user 'smtp username' \
                    --outgoing-pass 'smtp_password`;

exec(command, (error, stdout, stderr) => {
  if (error) {
    console.error(`Error: ${error.message}`);
    return;
  }
  if (stderr) {
    console.error(`stderr: ${stderr}`);
    return;
  }
  console.log(`stdout: ${stdout}`);
});


Then do pm2 start maildev.js 


