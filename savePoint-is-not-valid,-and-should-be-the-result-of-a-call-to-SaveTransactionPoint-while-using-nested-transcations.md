I am using following code:

     database.RunInTransaction(() =>
          {
                    int dbVersion = (int)cmd.ExecuteScalar<int>();
                    if (dbVersion < DatabaseConstants.DATABASE_VERSION)
                    {
                        /**
                         * Set the db version
                         */
                        string queryStr = string.Format("PRAGMA user_version={0}", DatabaseConstants.DATABASE_VERSION);
                        var updCmd = db.CreateCommand(queryStr);
                        updCmd.ExecuteNonQuery();
                        OnUpgrade();
            });
                database.Commit();        
            }

//Onupgrade method
    public void onUpgrade(){
     //inserting list of person
     database.RunInTransaction(() =>
                {
                    //insert(TableNamePerson,Person)
                  });
         database.Commit();

        //insering list of phone numbers
             database.RunInTransaction(() =>
                {
                  //insert(TableNameContacts,ContactD)
               });
               database.Commit();        
            }

}