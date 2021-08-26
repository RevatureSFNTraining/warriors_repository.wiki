## Challenge I
**Create a class that has a method to add 151 accounts, with unique names, to your org.**
### Christopher Dirkswager
```
public class AddDroid {
//Method will add 151 new droid accounts. 
//BB-0F through BB-150F. It returns database upsertresult object.
	Public Database.UpsertResult[] AddBatch24B(){
		// Create an empty list of Accounts
		List<Account> droidSet = new List<Account>();
		// set droidSet values for each account within the list.
        for (Integer i = 0; i<droidSet.size(); i++) {
    		//how do I update Account variables 🚫
		droidSet(i).FirstName = 'BB-' + i + 'F';
		}	`
        //Upsert? I don't know. HAH⚠️
    	Database.UpsertResult[] UR = Database.upsert(droidSet, true); 
    	
        return UR;
     }
}
```

### Joseph Gay
```
public class AccountService {
	
    public void createAll() {
        list<Account> acctList = new List<Account>();
        
        for (integer i = 1; i <= 10; i++) {
            Account sampleAcct = new Account(Name = 'Sample Account ' + i);
            acctList.add(sampleAcct);
            system.debug('Creating account: ' + sampleAcct.Name);
        }
		
        system.debug('Created accounts successfully');        
        insert acctList;
    }
}
```

## Challenge II
**Query for the accounts you made, and then remove only those accounts from the database.**
### Joseph Gay
```
public class AccountService {
	
    public List<Account> getAll() {
        list<Account> acctList = [
            SELECT Name FROM Account
            WHERE Name LIKE 'Sample Account%' 
            ORDER BY Name ASC NULLS FIRST
        ];
        
        system.debug(acctList);
        return acctList;
    }
    
    public void deleteAll() {
        list<Account> acctList = [
            SELECT Name FROM Account 
            WHERE Name LIKE 'Sample Account%'
        ];
        
        system.debug('Deleted accounts successfully');
        Database.delete(acctList, false);
    }
}
```

## Challenge III
**Query for all Contacts without an email and/or a phone field and give default values for those fields**

## Challenge IV
**Create a map of Accounts to Contacts with the default email or phone value. Accounts that do not have any Contacts with the default email or phone value should be ignored.**



