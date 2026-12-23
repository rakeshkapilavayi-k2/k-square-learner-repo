> Hi Farhan,
>
> Thank you for the IT guide. It helped us build a script that pulls one claim from all four systems onto one page. While testing it we found three places where the systems differ from the guide. This is probably because they changed after March 2022. Each one takes about a minute to check:
>
> 1. **Finance file:** the guide says `amount` is in rupees. For MM-POL-23310 the file shows 1845000, which looks like paise (Rs 18,450). Check: `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`. Could you confirm the column is in paise?
> 2. **CustomerHub start date:** the guide says it always matches PolicyMaster. For MM-POL-28807 (claim C-1208), CustomerHub shows 2021-10-01 and PolicyMaster shows 01/10/2026. Could you confirm which date is correct?
> 3. **PolicyMaster call limit:** the guide says 60 calls per minute. In three tests, calls 1 to 10 were answered and call 11 was refused with a 429 error. Check: `python3 check_limit.py`. Could you confirm the real limit?
>
> To keep going, we would only need read-only access to the three systems and the finance folder, until 10 January 2027. We will stay under the PolicyMaster limit so the branch offices are not affected.
>
> Thanks again,
> Rakesh