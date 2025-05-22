LiC uses the Library of Congress Name Authority File as the standardized vocabulary for names of people. 
To locate a place referenced in your text in the LCNAF, look it up here: [https://id.loc.gov/authorities/names.html](https://id.loc.gov/authorities/names.html). 

Note that this authority includes historical personages primarily, but some very well-known fictional characters are also represented. An author may reference persons with alternative spellings of their names, and disambiguation is often necessary (which Darwin—Erasmus or Charles?). You will likely need to do some general Internet research to help you ensure you’re looking for the right person. 
The string of numbers in the “identifier” column is the unique identifier for that person (for Mary Shelley, it is n79061063. Clicking into the name you’re interested in will give more information.
 
<img width="478" alt="LCNAF" src="https://github.com/user-attachments/assets/f921e5b6-b7e1-4e3c-b70d-094ec2825b77" />

## Encoding the XML
In your XML, you’ll need to encode the person named with the appropriate tags, as follows:
### In the header:
`<author>`
`<persName type="lcnaf" key="n79061063">`
              `<forename>Mary</forename>`
               `<surname>Shelley</surname>`
           `</persName>`
`</author>`

### In the body of the text:
`[…] under such circumstances, I should certainly have thrown <persName type="lcnaf" key="n80043375">Agrippa</persName> aside, and, with my imagination warmed as it was, should probably have applied myself to the more rational theory of chemistry which has resulted from modern discoveries.[…]`
Once a sufficient number of persons have been encoded, you will want to update the linked data connections. 
