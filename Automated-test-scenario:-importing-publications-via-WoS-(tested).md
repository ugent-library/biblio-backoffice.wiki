# Automated test scenario: importing publications via WoS

## Normal flow

1. - [ ] Log in as researcher
1. - [ ] Navigate to publications via left hand navigation bar
1. - [ ] Click the «Add Publication» button in the top right
1. - [ ] Select «Import from Web of Science» from radio button list
1. - [ ] Click the «Add publication(s)» button in the top right
1. - [ ] See screen to upload files, via interface (clicking) or dropzone (drop file)
1. - [ ] Upload a WoS file with multiple publications (exported full text, full records, from WoS according to the [guidelines](https://onderzoektips.ugent.be/en/tips/00002067/))  
Example file: [savedrecs-multiple-wos.txt](https://github.com/ugent-library/biblio-backoffice/files/10337405/savedrecs-multiple-wos.txt)
1. - [ ] Assert that the upload spinner is visible
1. - [ ] See an overview of all publications that were imported (3 out of 4)
1. - [ ] Delete 2 publications (keeping "Microbiological characteristics and applied preservation method of novel ready-to-eat vegetarian spreads and dips")
1. - [ ] Attempt to publish the remaining publication via «Publish all to Biblio» button
1. - [ ] Verify that a validation error is displayed: "Unable to publish a publication due to the following errors / At least one UGent author is required"
1. - [ ] Close the validation error popup
1. - [ ] Click the «People & Affiliations» button
1. - [ ] Click the «Add author» button (opens popup)
1. - [ ] Type "Dries" in first name field
1. - [ ] Type "Moreels" in last name field
1. - [ ] Find the search result with "Active UGent member" badge and click the "Add author" button next to it
1. - [ ] Verify that Dries Moreels is selected
1. - [ ] Click the «Save» button to add the author and close the popup
1. - [ ] Click the «Back to "Review and publish" overview» button to go back to the imported publications screen
1. - [ ] Publish the remaining publication via the "Publish all to Biblio" button
1. - [ ] Verify that the publication is published

## Alternate flows

1. ...

## TODO:

- Verify errors reported after WoS import (not yet implemented)