# Verifying Releases

To verify the release of a ZenID version, follow these steps:
1. Download all the .zip files related to the version and put them in one folder. You can find these files on the [downloads page](https://downloads.zenid.cz/).
2. Download the verify_signature.ps1 script from [this link](https://raw.githubusercontent.com/ZenIDTeam/ZenidKeys/main/verify_signature.ps1), save it with the .ps1 extension.
3. Open PowerShell and run the script by entering the command <path_to_the_unzipped_script>\verify_signature.ps1 -sf <path_to_the_downloaded_zip_files> [-cf <path_to_cosign>].
If you don't provide a path to the folder where cosign.exe can be found, Cosign will be downloaded to a temp folder and deleted after the script completes.

If you encounter an error stating "\verify_signature.ps1 cannot be loaded because running scripts is disabled on this system," you will need to change the execution policy to either RemoteSigned or Unrestricted. Here's how to do it:

1. Open PowerShell as an administrator.
2. Use the following command to change the execution policy to RemoteSigned: Set-ExecutionPolicy RemoteSigned

If you want to change the execution policy back to the default policy after running the script, you can use the following command: Set-ExecutionPolicy Restricted

**Example:** 

* Download all version-related .zip files 

<img width="1460" alt="image" src="https://user-images.githubusercontent.com/55926809/219650284-72630fb0-022f-4664-a426-f4042eb666ee.png">


* Place the .zip files in one folder that doesn't contain any other files

<img width="805" alt="image" src="https://user-images.githubusercontent.com/55926809/219646574-56e288d9-19ff-4c50-8ae9-281a559143c3.png">



* Download the Powershell script [verify_signature.zip](https://github.com/ZenIDTeam/ZenID/files/10766222/verify_signature.zip) and unzip it

<img width="808" alt="image" src="https://user-images.githubusercontent.com/55926809/219651182-0820cdc4-aa26-42fb-a4cc-72554f01f89b.png">


* Run the script in powershell...

<img width="860" alt="image" src="https://user-images.githubusercontent.com/55926809/219686636-30648cb5-5ba9-418f-8a0f-6e9a868c3e16.png">
