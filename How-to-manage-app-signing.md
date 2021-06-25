If the app is not signed properly, a url bar will be shown at the top of the page.  
<img src="https://raw.githubusercontent.com/FireLemons/DocumentationMaterials/main/img/untrustedTWA.png?v=4&amp;s=200" alt="untrusted TWA" height="500px">

##### To sign the app, first generate a key.  
Name the key file `CASA_keystore.jsk` and put it one level above the repo root.  
Use the same password for the keystore file and key.  
https://developer.android.com/studio/publish/app-signing#generate-key

##### Next make a `keystore.properties` file at the repo root containing:  

    App.signing.storeFile=../../CASA_keystore.jsk
    App.signing.password=password-from-above
    App.signing.alias=your-alias-from-above

##### Next generate a fingerprint for the key using the same 3 fields
    keytool -list -v -keystore [path] -alias [alias] -storepass [password] -keypass [password]
the output should look something like `CC:92:56:F9:DE:F0:A1:AD:9F:B0...`

Take the output and set an environment variable where the website is hosted called `ANDROID_CERTIFICATE_FINGERPRINT`