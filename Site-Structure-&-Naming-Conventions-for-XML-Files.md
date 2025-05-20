Literature in Context uses a combination of GitHub and AWS to store and make available database contents. All XML data is stored on GitHub at https://github.com/LiteratureInContext/LiC-data (main branch is production; development branch is development). 
XML files are stored in the data folder in the GitHub data repository, nested inside folders for each author by lastname. Note that the author folders should use title caps. 
 
<img width="419" alt="Github1" src="https://github.com/user-attachments/assets/9af3059f-d94d-4f35-af52-5af905170e68" />

Each digital edition is stored in a single XML file inside the author folder. For instance, inside LiC-data/data/Austen are the XML files for _Lady Susan_, _Northanger Abbey_, _Pride and Prejudice_, and `Sanditon`.
 
<img width="478" alt="Github2" src="https://github.com/user-attachments/assets/230d56d0-1079-4e31-9b4f-36bd96c98980" />

Each digital edition uses the naming convention “author-title.xml” in all lowercase. This filename is important because it is also the unique xml:id for each text in the database, and that is what helps us connect the files referenced in the XML to the storage space on AWS. Note the namespace line in the xml file that also contains the unique xml:id for Northanger Abbey:
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="austen-northanger-abbey">
