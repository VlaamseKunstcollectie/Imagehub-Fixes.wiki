# CSV files with metadata for enrichment and translation

Here is a rundown of every CSV file and how it should be used to enrich the LIDO files coming from the datahub. Use this info in conjunction with the example CSVs to create an ETL pipeline from datahub to datahub 2. 

## 200LIDOFiles.csv

This is the first CSV that needs to be read to extract LIDO work IDs from the Datahub. Once this has been done, some of the columns in this CSV, in addition to the other CSVs, need to be used to enrich the extracted LIDO files, after which they need to be deposited in Datahub 2. 

This CSV has the following columns:

- WorkPID: This is the Work PID of the work that the LIDO file  extracted from Datahub should refer to
- Data URN: This URN can be fed to the Datahub to extract its LIDO file, in the format http://datahub.vlaamsekunstcollectie.be/api/v1/data/{DataURN}.xml
- IsPartof: this is used to refer to another LIDO XML file related to this one. This info should be inserted in the RelatedWorksWrap. An example can be found in the MulLido1Image example folder. The contents of this cell should go into RelatedWork, and the IsPartOf should go in  RelatedWorkRelType. example:

`
<lido:relatedWorkRelType>
<lido:conceptID lido:type="URI">http://purl.org/dc/terms/isPartOf</lido:conceptID>
<lido:term xml:lang="en">is part of</lido:term>
</lido:relatedWorkRelType>
`

- HasPart: this is used to refer to another LIDO XML file related to this one. This info should be inserted in the RelatedWorksWrap. An example can be found in the MulLido1Image example folder. The contents of this cell 
should go into RelatedWork, and the HasPart should go in  RelatedWorkRelType. example:

`
<lido:relatedWorkRelType>
<lido:conceptID lido:type="URI">http://purl.org/dc/terms/hasPart</lido:conceptID>
<lido:term xml:lang="en">has part</lido:term>
`

- nextinsequence: HasPart: this is used to refer to another LIDO XML file related to this one. This info should be inserted in the RelatedWorksWrap. An example can be found in the MulLido1Image example folder. The contents of this cell should go into RelatedWork, and the nextInSequence should go in  RelatedWorkRelType. There is no Dublin Core metadata term for this, so it should be treated as a local term. example:

`
<lido:relatedWorkRelType>
<lido:conceptID lido:type="local">nextInSequence</lido:conceptID>
<lido:term xml:lang="en">followed by</lido:term>
`

- copyright status: The Copyright status is a URL referring either to a Creative Commons license or a Rightsstatements.org license. The info here should be recorden in the RightsResource tags for its relevant resource. The copyright status applies to the resource (image) of the work, not to the copyright status of the Work itself, or the LIDO file. an example of how this should be recorded is:

`
<lido:rightsResource>
          <lido:rightsType>
            <lido:conceptID lido:type:"URI" source="Creative Commons">https://creativecommons.org/publicdomain/zero/1.0/</lido:conceptID>
            <lido:term>CC0</lido:term>
            </lido:rightsType>
        </lido:rightsResource>
`

- LUKAS foto ID: This is the number used by LUKASWeb to identify its resources. There can be one or multiple LUKAS photos associated with a LIDO file. If there are multiple photos associated with the same LIDO file, the row will be duplicated in the CSV, but will have a different LUKAS photo ID. Every photo ID should be added as a separate resource in the LIDO file. An example of how this should be recorded is:

`
<lido:resourceSet>
        <lido:resourceID lido:type="local">0030251001</lido:resourceID>
        <lido:resourceSource lido:type="holder of image">
			    <lido:legalBodyName>
				    <lido:appellationValue>
			  	  Lukas, Arts in Flanders
				    </lido:appellationValue>
			    </lido:legalBodyName>
		    </lido:resourceSource>
	<lido:rightsResource>
          <lido:rightsType>
            <lido:conceptID lido:type:"URI" source="Creative Commons">https://creativecommons.org/publicdomain/zero/1.0/</lido:conceptID>
            <lido:term>CC0</lido:term>
            </lido:rightsType>
        </lido:rightsResource>
      </lido:resourceSet>
`

an example row of this csv:

|Work PID|Data URN|IspartOf|HasPart|nextinsequence|copyright status|LUKAS foto id
| --- | --- | --- | --- | --- | --- |---|
|http://kmska.be/collection/work/id/523-525bis|oai:datahub.vlaamsekunstcollectie.be:kmska.be:523-525bis||http://kmska.be/collection/work/id/524 ; http://kmska.be/collection/work/id/523 ; http://kmska.be/collection/work/id/525 ; http://kmska.be/collection/work/id/525bis||https://creativecommons.org/publicdomain/zero/1.0/|0030717000

## 200titles.csv

This contains a row for every row in 200LIDOfiles.csv. Where LIDO WorkPIDs were duplicated in 200LIDOFiles, the same has been done here. For every row, there is a title both in Dutch and in English. 
origin LIDO files can either have titles in different languages formatted as such:

`
<lido:objectIdentificationWrap>
      <lido:titleWrap>
        <lido:titleSet>
          <lido:appellationValue lido:pref="preferred">Laatste Oordeel</lido:appellationValue>
          <lido:appellationValue lido:pref="alternate">Le Jugement Dernier</lido:appellationValue>
          <lido:appellationValue lido:pref="alternate">Last Judgement</lido:appellationValue>
          <lido:appellationValue lido:pref="alternate">Das Jüngste Gericht</lido:appellationValue>
        </lido:titleSet>
`

In this case, for the "nl" descriptivemetadata wrapper only the Dutch version needs to be kept, xml:lang set to "nl" and lido:pref="preferred" kept. In the "en" descriptivemetadata wrapper the same needs to happen, but then with the English title, xml:lang="en" and "lido:pref="preferred".
In the other case the origin LIDO XML only has a title in a single language, mostly Dutch. 

`
<lido:titleWrap>
        <lido:titleSet>
          <lido:appellationValue lido:pref="preferred" xml:lang="nl">Annunciatie</lido:appellationValue>
          <lido:sourceAppellation xml:lang="nl">342</lido:sourceAppellation>
        </lido:titleSet>
      </lido:titleWrap>
`

in this case, keep the title and its attributes as is for the "nl" descriptivemetadata wrapper, and the same but with xml:lang="en" and no lido:sourceappellation needs to be put in the "en" descriptivemetadata wrapper, with the english title replacing the dutch one. 
It is possible that no translation of a title is present. In this case, copy and keep the dutch title with xml:lang="nl" in the "en" descriptivemetadatawrapper. 

example row:

|WorkPID|nl|en|
|---|---|---|
|http://mskgent.be/collection/work/id/1998-B-112|De wraak van Hop-Frog|Hop-Frog's Revenge|