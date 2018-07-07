## Info
The Database is based on [Room](https://developer.android.com/topic/libraries/architecture/room).
The class :`DatabaseAdapter.java` is the access-class to the database.

To work with the Database you have to create a `DatabaseAdapter`.


## Methods:
* `(Constructor)` DatabaseAdapter([Application](https://developer.android.com/reference/android/app/Application) application)
* [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)<[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Vocable](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-vocable)>> `getAllVocables`()

* [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)<[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Subgroup](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-subgroup)>> `getAllSubgroups`()

* [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)<[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<[Supergroup](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-supergroup)>> `getAllSupergroups`()

* [Vocable](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-vocable) `getVocablebyId`([String](https://docs.oracle.com/javase/9/docs/api/java/lang/String.html) id)

* [Subgroup](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-subgroup) `getSubgroupbyId`([String](https://docs.oracle.com/javase/9/docs/api/java/lang/String.html) id)

* [Supergroup](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-supergroup) `getSupergroupbyId`([String](https://docs.oracle.com/javase/9/docs/api/java/lang/String.html) id)

* [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)<[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<Vocable>> `getVocablesbySubgroup`(String id)

* [LiveData](https://developer.android.com/topic/libraries/architecture/livedata)<[List](https://docs.oracle.com/javase/8/docs/api/java/util/List.html)<Subgroup>> `getSubgroupbySupergroup`(String id)

* void `insertVocable`([Vocable](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-vocable) vocable)

* void `insertSubgroup`([Subgroup](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-subgroup) subgroup)
* void `insertSupergroup`([Supergroup](https://github.com/atalantus/Wokabel-App/wiki/Dokumentation-%7C-Klassen#class-supergroup) supergroup)


## Structure:

![Structure:](https://cdn.discordapp.com/attachments/448459782324748288/464905602255159296/graph1.png)

