<!--- !!! Move to Testing !!! -->
 4. Test whether Pyzor works correctly:
      1. Issue: 
         ```shell   
         echo "test" | spamassassin -D pyzor 2>&1 
         ```
      2. Check whether output presented by the previous command includes: `2.0 PYZOR_CHECK            Listed in Pyzor (http://pyzor.sf.net/)`
<!--- END !!! Move to Testing !!! -->


```shell
swaks --to john.doe@example.org --server localhost --data /usr/share/doc/spamassassin/examples/sample-spam.txt
```