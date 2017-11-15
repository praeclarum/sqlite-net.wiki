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


      public void onUpgrade(){
         //inserting list of person
         database.RunInTransaction(() =>
                {
                    //insert(TableNamePerson,PersonData)
                  });
         database.Commit();

        
             database.RunInTransaction(() =>
                {
                  //insert(TableNameContacts,ContactData)
               });
               database.Commit();        
            }

}

While using nested transactions, I am getting following exception:

savePoint is not valid, and should be the result of a call to SaveTransactionPoint while using nested transcations
