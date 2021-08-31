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
In the output, look for the line starting with `SHA256: `
It should look something like `SHA256: CC:92:56:F9:DE:F0:A1:AD:9F:B0:C1:45:12:C7:77:31:F5:76:36:23:9C:95:E0:B5:2B:D8:C6:E8:BF:30:ED:70`

Copy the part starting at `CC:92...` and set an environment variable where the website is hosted called `ANDROID_CERTIFICATE_FINGERPRINT` to the value