# How-to-Use
TODO
# Tips and Tricks
- Double click on a tab bar in order to rename it
# Troubleshooting Guide
### Error 3000: Invalid Import
This error is caused by importing an invalid excel sheet from GW2 Efficiency using the `Material Tracker Tool`. The common cause for this error is when the user selects `Use own materials: Yes` on GW2 Efficiency and then proceeds to export the `Used own materials` excel sheet, instead of the `Shopping List` excel sheet. Refer to the following screenshots:

`Used own materials`(Incorrect):

![ownmats](https://user-images.githubusercontent.com/54217603/122135998-772cb680-cdf6-11eb-8532-a879ee7cd5f8.png)

`Shopping List` (Correct):

![shoppinglist](https://user-images.githubusercontent.com/54217603/122136114-ae02cc80-cdf6-11eb-9628-3c3124367f59.png)

### Error 3001: Invalid Tab Name
This error is caused when the user attempts to enter an illegal tab name (either adding new tab or renaming). The common causes for this is the following:
- `Tab name already exist`: User is attempting to enter a name that they have already created
- `Tab name cannot begin with a number`: User is attempting to enter a name that starts with a number, I.E. '123Tab', '9Sunrise'
- `Tab name cannot contain '-' or '.'`: User is attempting to enter a name that contains either a '-' or '.', I.E. 'Dawn-Sunrise', 'Dawn.Sunrise'