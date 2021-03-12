For each map there are two CSV files. One file defines the elements in the map the other file defines the connections between the elements.
For the maps in this repo the standard columns for each CSV file type (element, connections) are:

### Elements CSV: /diagrams/vc-spec-map/vc-spec-map-elements.csv
|Label|Tags|Type|Title|Document Type|URL|Description|Repo URL|Maturity|Spec Last Reviewed Date
|---|---|---|---|---|---|---|---|---|---|
* Label - the slug text that should appear on the element - usually a hyphenated sort name for the specification document
   * Each label should be unique within all element type labels. This is not required by the kumu map but is needed for logical map navigation and use.
* Tags - Could vary by element but in the initial maps is used to at least tag the organization that is controlling the specification document such as W3C, DIF, IETF etc. Can be blank when not under the control of a recognized organization. Some elements may have multiple bodies associated with it such as when the document indicate it is a W3C document but is not homed in a W3C working group. Tags for other attributes may be added as well. 
* Type - the element type. core, non-core or intermediate. 
   * core indicates documents under the control of an organization that is part of the Identity/VC community such as did-core. 
   * non-core represents all other documents- examples of non-core would be an IETF JWK spec as it is not a spec under the maintenance of the Identity/VC community
   * intermediate represents a logical connection for a 1 to many relationship to other core and non-core documents. For example if Spec A depends on the use of either Spec B or Spec C then in the map Spec A would connect to an intermediate which connects to Spec B and Spec C.
      * the label for the intermediate type should be [PARENT-ELEMENT_LABEL]-1-of-[a-z] for example for well-known-did with a 1 to many intermediate the label should be well-known-did-1-of-a. If a parent element had multiple such relationships then the final character is incremented to make each intermediate type unique such as [PARENT]-1-of-a and [PARENT]-1-of-b
      * the outgoing connection types from an intermediate element should match the incoming connection type
      * all incoming connection types (if there is more than one) must be of the same type
* Title - the full title of the document; the long name
* Document Type - indicates whether it is an information draft, RFC, standards candidate etc. The value of "other" is used for anything without a recognized document type. If the element is not a document at all then the field can be left blank; this is useful when using an element as a placeholder for a bunch of similar type documents too numerous to list.
* URL - the URL to the document
* Description - additional notes or text that are wished to further describe the document.
* Repo URL - the URL to the version control repository for the specification document
* Maturity - a simple indicator for clustering, coloring, performing analysis etc. that indicates the maturity stage relative to being a standard. Common values but not an exhaustive list is:
   * EMPTY
   * Informational
   * Draft
   * Community Group
   * Working Group
   * Candidate Recommendation
   * Standard
* Spec Last Reviewed Date - The date in MM/DD/YYYY format for when the specification was last reviewed for any changes that would impact the map.

### Connections CSV: /diagrams/vc-spec-map/vc-spec-map-connections.csv
|From|To|Type|Label|
|---|---|---|---|

* From - the "from" element label or id for the connection
* To - the "to" element label or id for the connection
* Type - the connection type. Should be one of the following:
   * depends
   * references
   * implements
   * extends
   * related
* Label - the label that should be show for that connection usually and at the moment always this is the same as the Type value.
