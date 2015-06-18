To install Similarity, follow these steps. If you have any problems please post to the project wiki.

* Download the source code by either cloning to your desktop or by downloading the zip archive at https://github.com/GuerrillaAnalytics/similarity
* In the root folder of the project, you will find a `BUILD.BAT` file. 
* Edit `BUILD.BAT` as per the instructions within the file. 
* Execute `BUILD.BAT` to compile C# code into a DLL and create a HEX string from the DLL file
* Edit the SQL installation file `1000_DROP_AND_CREATE_ASSEMBLY.SQL` to include the HEX strings created by the Build file. Note the Hex string representation of the DLLs is required because a SQL Server database very often does not have permissions to access your local DLL file.
