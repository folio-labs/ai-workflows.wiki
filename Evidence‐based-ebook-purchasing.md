One model of purchasing electronic resources for libraries is evidence-based acquisition (EBA). The details of EBA agreements vary, and can be for a variety of different resource types include videos and books. This use case considers an EBA model for ebooks where the institution will enter an agreement to pay an amount for which they get:

* Access to a large and wide ranging ebook package for a period of time (typically 1 year)
* The option to 'purchase' (i.e. permanently have access / add to their collection) books from the package up to a specified amount.

The titles in the collection will have different prices associated with them for permanent use.
The idea is that by seeing which books in the large collection are used, you can make more informed purchasing decisions. However the purchasing decision will rarely simply be "buy the most used books up to the total amount that is available" but rather a more nuanced process informed by local information trying to ensure that the institution gets the best possible value from the money being spent. 

## Stakeholders
- Content selectors / subject librarians
- ERM librarians
- Faculty

### Ethical / privacy concerns using AI / LLMs in the process
- Sharing commercially in confidence terms (e.g. via licenses or monetary amounts paid)
- Sharing institutional confidential information (bank information or monetary amounts when processing invoices)
- Bias in recommendations for purchase (if an 'AI' is making or informing purchase decisions, do we understand on what basis recommendations are being made and what biases might be implicit in those recommendations)

## Requirements
1. Ability to aggregate various data from a range of different sources including spreadsheets and library systems
1. Ability to analyse the data to make the best use of available funds while meeting local collection development and access requirements

## Possible Workflow
1. Have access to large package of ebooks for a period of time (e.g. 1 year)
1. Get a spreadsheet report of the usage and cost of each book in the package
1. Decide which books should be selected based on a number of factors, with the aim being to make the most of a pre-agreed limit or minimum purchase (set as part of the agreement to access the package). The factors that inform this process include:
   1. The spending limit and or minimum (which would have been part of the original agreement)
   1. Cost and Usage based on publisher/supplier report (both need to be considered as e.g. a selection cheaper ebooks might have more usage total than the most used, but more expensive, ebook(s))
   1. Use of books on course reading lists in the institution
   1. Availability of books through other existing agreements
   1. Decide whether to spend additional funds on further purchases
1. Inform publisher of purchase decisions
1. Update information locally on which books have been permanently added to the collection as a result of this process. This could include:
   1. adding or update catalogue records
   1. updating discovery solutions
   1. updating the record of the agreement/purchase order to indicate the purchased books

##Partial swimlane diagram
The following swimlane diagram makes various assumptions about how a library might manage an EBA package, and mainly focusses on ensuring the data is available for discovery (both in inventory and in a KB) and the agreement is recorded using the agreements app. It treats the decision making process of what to purchase (which may be the most complex and nuanced part of the process where humans spend time trying to make a complex calculus of the best outcome and use of resources) as blackbox. It also doesn't properly consider the order and invoicing aspects and ignores the need to record license terms. Finally it assumes that the FOLIO instance is ready to go with an order and agreement for the supplier (i.e. no need to setup a new organisation, funds are available and can be allocated to the order/invoice etc.)

![EBA example workflow in FOLIO (1)](https://github.com/user-attachments/assets/bf824bd7-d9ac-4e1c-99e9-6916e1528695)

## Folio modules and systems
- Inventory
- eHoldings
- Agreements
- Orders
- Invoices
- Finance
- Circulation
- eUsage
- Course reading

## External systems
- Usage statistics in Spreadsheets
- COUNTER stats (XML)
- Discovery KB

## Resources
- Emerald EBA model https://www.emeraldgrouppublishing.com/evidence-based-ebooks-acquisition
- Beyond usage – Selection strategies for EBA programs https://doi.org/10.1016/j.acalib.2023.102662