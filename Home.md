**## MongoDB**

**Installation:**

* For Windows Donwload an install on C:\mongodb: https://www.mongodb.com/download-center#community
* Docker: https://hub.docker.com/_/mongo/
* For other OS use a package manager: yum, apt, hombrew, npm
* Create directories for data and logs: 
            mkdir c:\data\db
            mkdir c:\data\log
* Go to Environment Variables' and set path for MongoDB, as C:\Program Files\MongoDB\Server\3.2\bi'.

**Start:**

* mongod
* for open the mongo shell: mongo
* Also you can access using https://robomongo.org/ and use javascript to run scripts or just edit using the robomongo interface. 
* If you are running a java application integrated with mongo ussing Spring data, Morphia or some ORM just create and modify your entities.

