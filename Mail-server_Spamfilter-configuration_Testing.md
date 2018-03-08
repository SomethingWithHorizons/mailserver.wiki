1. Test whether Pyzor works correctly<!-- Add what is "correctly"!!! -->:
      1. Issue: 
         ```shell   
         echo "test" | spamassassin -D pyzor 2>&1 
         ```
      2. Check whether the table presented by the previous command includes: `2.0 PYZOR_CHECK            Listed in Pyzor (http://pyzor.sf.net/)`

2. Test whether a spam score is added to the header <!-- elaborate on what is tested in this step!!! e.g. explain how to check the results, etc. -->:

   ```shell
   swaks --to john.doe@example.org --server localhost --data /usr/share/doc/spamassassin/examples/sample-spam.txt
   ```