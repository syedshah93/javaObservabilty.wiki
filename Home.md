Welcome to the javaObservabilty wiki!

**We will document the technical aspects in this wiki pages.**

# Jasypt

I have integrated the Jasypt, we can now start using the Secrets by encrypting them.

## Steps to Encrypt a secret

Run this command from the root directory of the java project:

`mvn jasypt:encrypt-value -Djasypt.encryptor.password=javatechie -Djasypt.plugin.value=Password`

* input: Password (Actual password to be encrypted)
* password: javatechie (the secret key chosen by you)
* algorithm: PBEWithMD5AndDES (default algorithm used)

After running the above command, you will have some text which is the encrypted form of your sensitive data.
We will use this encrypted text in place of the actual passwords.

## Steps to use the Encrypted Secret

We have the encrypted text now. Which is in the form `SK63EHu7MYyfiR/l4OFc3G3xmpOOIVP4Qevzg3U4m5tB4bsXc+j87xvesQasasasas1`

We can use this encrypted text in our app, and decrypt it.

For passing the Encrypted text, we just have to write it using the below form.

`ENC(<secretText>)`

`ENC(SK63EHu7MYyfiR/l4OFc3G3xmpOOIVP4Qevzg3U4m5tB4bsXc+j87xvesQasasasas1)`

Note: We must use the same Jasypt password/key to encrypt and decrypt the sensitive data. We can share it through other secure means.

Reference: https://javatechie4u.medium.com/spring-boot-password-encryption-using-jasypt-9ee731701e70
