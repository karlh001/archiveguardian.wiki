## How AG Works

Each object is checked against a known hash. If the object has not been seen by AG yet, a meta data hash object will be created next to it. Further running of the script will result in the object being checked against the hash. Some objects change, you know which are corrupted and need restoring for backup. Many integrity fails informs you that your media is damaged, such as faulted hard drive.  


#### Objects Before Running

![Before](https://github.com/karlh001/www-public/blob/main/Projects/ArchiveGuardian/pasted_image.png?raw=true)

#### Objects After Running

![After](https://github.com/karlh001/www-public/blob/main/Projects/ArchiveGuardian/pasted_image001.png?raw=true)

As you can see, a small text file will be created to store the object's metadata. This hash file is then used to check the object's integrity at a later date. It contains date process, hash, object path, size and program version.  

