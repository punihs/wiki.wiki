# video https://www.youtube.com/watch?v=wFqLRRFlxNE

step 1: Install docker

step 2: install ./install.sh from self hosted file

step 3: nginx setup


setup email:

Edit sentry.config.yml

###############
# Mail Server #
###############

#mail.backend: 'smtp'  # Use dummy if you want to disable email entirely

mail.host: 'email-smtp.us-east-1.amazonaws.com'

mail.port: 25

mail.username: '' // smtp user name

mail.password: '' // smtp password

mail.use-tls: true

mail.use-ssl: false
#The email address to send on behalf of

#mail.from: 'root@localhost'

mail.from: ''




# Reload sentry

docker-compose restart