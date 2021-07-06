Welcome to the electron-ldap-client wiki!

# FAQ
 - Adding Attributes
   ```
   key=value form

   ex) givenName=yourName
   ex) userPassword=crypt:yourPasssword

   Click 'Save'!
   ```

 - Modify Attributes
   ```
   ex) oldEncryptPassword #userPassword
   -> Modify to 'crypt:newPlainPassword'
   -> Modify to 'ssha:newPlainPassword'

   ex) test@test.com #email
   -> Modify to 'test1@test2.com'

   Click 'Save'!
   ```
 - Possible userPassword Algorithm
   - ssha
   - smd5
   - sha
   - md5
   - crypt(md5)