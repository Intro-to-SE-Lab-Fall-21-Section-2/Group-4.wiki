![image](https://user-images.githubusercontent.com/89616312/135545166-06f3c578-fe4a-4801-9efa-b80e04f1d5ad.PNG)

Some notable deviations from the proposed class diagram above:
1. The Email class no longer contains "CCs" and does now contain "UID" as these changes were necessary to enable implementation of the program.
2. The relationship between "Email" and "Account" could now be better described as "sent to."
3. The following attributes of account were not used and can thus be considered removed:
> Account Name
> Verification
> Master Account
> StartPasswordRecovery
> StartUsernameRecovery
4. The entire class of "Person" was not used as this information is not needed to access emails and provide required information (removed to reduce complexity)