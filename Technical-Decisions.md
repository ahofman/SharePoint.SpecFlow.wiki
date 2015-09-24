# Keep Credentials Out Of the Repository



# Givens and Thens are idempotent; Whens are not

Because test runs must be repeatable, Given operations must be idempotent.

# Use the CSOM

So that the same codebase can target SharePoint on-prem and SharePoint online, we prefer SharePoint's Client Side Object Model (or CSOM) wherever possible.