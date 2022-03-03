Welcome to the electron-ldap-client wiki!

# FAQ

## Shortcut List
_**in 'Edit Attribute'**_
  - **Save** (Not apply LDAP Server)
    ```
    Ctrl+S (win)
    Command+S (mac)
    ```
_**in 'Main Page'**_
  - **Save** (Apply LDAP Server)
    ```
    Ctrl+S (win)
    Command+S (mac)
    ```
  - **Refresh LDAP Entry**
    ```
    F5 (win)
    Command+R (mac)
    ```

## Adding Attributes
   ```
   key=value form

   ex) givenName=yourName
   ex) userPassword=crypt:yourPasssword
   ```
   
   Click _**'Save'**_ Button!

## Modify Attributes
   ```
   ex) oldEncryptPassword #userPassword
   -> Modify to 'crypt:newPlainPassword'
   -> Modify to 'ssha:newPlainPassword'

   ex) test@test.com #email
   -> Modify to 'test1@test2.com'
   ```

   Click _**'Save'**_ Button

### Possible userPassword Algorithm
   - ssha
   - smd5
   - sha
   - md5
   - crypt(md5)