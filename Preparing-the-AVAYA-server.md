## Preparing the AVAYA call manager.

First of all you should tell AVAYA to send the logs somewhere. Here's how it's done:
- open "AVAYA Site Administration" or GEDI in your terminal
- authenticate
- enter following:<BR>
`list node-names all`<BR>

You'll receive following output:<BR>
```
                        NODE NAMES

Type     Name              IP Address
IP       CDR1              1.2.3.4
IP       CDR2              5.6.7.8
IP       SomeRecord_1      9.10.11.12
IP       SomeRecord_2      13.14.15.16
IP       procr             17.18.19.20'
```

Here you see that some CDR etries already exist. You shuld change them according to your collector parameters (the machine which will collect the logs).
- to change the ip of the collector, enter the following:
`change  node-names ip`<BR>
- to change the port of the collector, enter the following:
`change ip-services`<BR>
- to change the fields of the records, enter the following:
`change system-parameters cdr`<BR>
You'll get a large set of CDR features on two pages. Here's the first one:
```
change system-parameters cdr                                    Page   1 of   2 
                            CDR SYSTEM PARAMETERS

 Node Number (Local PBX ID): 1                     CDR Date Format: day/month
      Primary Output Format: customized    Primary Output Endpoint: CDR2    
    Secondary Output Format: customized  Secondary Output Endpoint: CDR1    
           Use ISDN Layouts? y                   Enable CDR Storage on Disk? n
       Use Enhanced Formats? n      Condition Code 'T' For Redirected Calls? y
      Use Legacy CDR Formats? y                 Remove # From Called Number? y
Modified Circuit ID Display? y                             Intra-switch CDR? y
                  Record Outgoing Calls Only? n     Outg Trk Call Splitting? y
  Suppress CDR for Ineffective Call Attempts? n       Outg Attd Call Record? y
      Disconnect Information in Place of FRL? y      Interworking Feat-flag? y
 Force Entry of Acct Code for Calls Marked on Toll Analysis Form? y
                                    Calls to Hunt Group - Record: member-ext
Record Called Vector Directory Number Instead of Group or Member? n
Record Agent ID on Incoming? n       Record Agent ID on Outgoing? y
     Inc Trk Call Splitting? y                  Inc Attd Call Record? y
  Record Non-Call-Assoc TSC? y           Call Record Handling Option: warning  
      Record Call-Assoc TSC? y   Digits to Record for Outgoing Calls: outpulsed
   Privacy - Digits to Hide: 0               CDR Account Code Length: 7 
```
It is important to use "customized" and "legacy" output format - in other case you get only empty string entries.<BR>
On page 2 the fiels are set:
```
change system-parameters cdr                                    Page   2 of   2 
                            CDR SYSTEM PARAMETERS

     Data Item - Length         Data Item - Length         Data Item - Length
 1: date             - 6   17: in-crt-id        - 3   33:                  -   
 2: space            - 1   18: space            - 2   34:                  -   
 3: time             - 4   19: out-crt-id       - 3   35:                  -   
 4: space            - 1   20: space            - 2   36:                  -   
 5: vdn              - 4   21: duration         - 4   37:                  -   
 6: space            - 2   22: space            - 2   38:                  -   
 7: calling-num      - 15  23: code-used        - 4   39:                  -   
 8: space            - 2   24: return           - 1   40:                  -   
 9: dialed-num       - 15  25: line-feed        - 1   41:                  -   
10: space            - 2   26:                  -     42:                  -   
11: sec-dur          - 5   27:                  -     43:                  -   
12: space            - 2   28:                  -     44:                  -   
13: in-trk-code      - 4   29:                  -     45:                  -   
14: space            - 2   30:                  -     46:                  -   
15: clg-num/in-tac   - 15  31:                  -     47:                  -   
16: space            - 2   32:                  -     48:                  -   

                              Record length = 104
```
Here's the most important are the field lengths, and the spaces between them. I assume you use same.
