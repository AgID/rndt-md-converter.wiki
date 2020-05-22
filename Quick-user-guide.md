**RNDT metadata converter** is a reusable solution that allows to query an [OGC CSW (Catalog Service for the Web)](https://www.ogc.org/standards/cat) and transform the metadata records returned, from a former metadata profile to another one revised, as long as both based on ISO Standard TS 19139. 

In Italy, from the 2011 Italian metadata profile (aligned and extending the [INSPIRE metadata TG v. 1.3](https://inspire.ec.europa.eu/documents/inspire-metadata-implementing-rules-technical-guidelines-based-en-iso-19115-and-en-iso-1)) to 2020 Italian metadata profile (aligned and extending the [INSPIRE metadata TG v. 2.0](https://inspire.ec.europa.eu/id/document/tg/metadata-iso19139)).

The solution can be used for a stricter transformation of metadata from INSPIRE TG v.1.3 to INSPIRE TG v.2.0 by using the XSLT script for INSPIRE transformation. Also, the XSLT script can be customized in order to transform metadata records against other (own) metadata profiles.

## Usage notes

The figure below shows the converter homepage.

<p align="center">
  <img width="725" height="626" alt="rndt-md-converter-homepage-en" src="https://github.com/AgID/rndt-md-converter/blob/master/images/converter-homepage-en.png">
</p>

The 3 input fields (parameters) are all required and shall be filled in as follows:

- _Organisation name_: the name of the organisation (i.e. public administration) provider of metadata records to be transformed.
- _Max records_: number of records that should be returned from the result set of the query and transformed. The maximum number is set to 100, but it can be changed. Value must be a positive integer.
- _Start position_: used to indicate at which record position the catalogue should start generating output or the first record to start querying. Value must be a non-zero positive integer.

Then click on **TRANSFORM** button.

The page below appears:


<p align="center">
  <img width="785" height="129" alt="rndt-md-converter-output-en" src="https://github.com/AgID/rndt-md-converter/blob/master/images/converter-output-en.png">
</p>

Click on **NEW REQUEST** button to return to the converter homepage and send a new request.

Click on **DOWNLOAD** button to download the result of the transformation, i.e. a compressed folder with the name
_&lt;date&gt; &lt;time&gt;\_&lt;organization-name&gt;.zip_.

The compressed folder (i.e. the output of the transformation) includes the following files:

- _ReadMe.txt_: a text file with a brief description of the folder content;
- _CSWResponseOLD.xml_: the CSW GetRecords response from the catalogue queried, based on the former metadata profile (such as 2011 Italian profile or INSPIRE TG v.1.3);
- _CSWResponseNEW.xml_: the CSW GetRecords response from the catalogue queried, based on the new metadata profile (such as  2020 Italian profile or INSPIRE TG v. 2.0), i.e. the response CSWResponseOLD.xml transformed through the XSLT script;
- _MetadataRecords.zip_: a compressed folder that includes the individual metadata records transformed.