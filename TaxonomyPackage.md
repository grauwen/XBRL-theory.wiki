# Taxonomy Packages -TAX files

Any XBRL processor should start by reading a single Taxonomy.

A Taxonomy is mostly a zip file provided by a Governmental organization, for instance the Dutch Taxomomy from www.sbr-nl.nl.

Can this be used immediately by any software implementation? The answer probably no.

Axiom 1: 

**The Taxonomy Packages standard is the starting point of any XBRL processor implementation.**

All XBRL standards are published on: https://specifications.xbrl.org/ and one of the XBRL standards is about Taxonomy Packages. https://specifications.xbrl.org/work-product-index-taxonomy-packages-taxonomy-packages-1.0.html

For convenience XBRL taxonomies are typically distributed as ZIP files, with accompanying human-readable documentation describing which of the component files should be considered entry points. This specification defines a standard format and location for a manifest file that can be included in such ZIP files that allows compliant tools to identify the entry points automatically. 

In principle all definitions of XBRL can be traversed by access the referenced URL's. But for most implementations this is not fast enough and often a production environment is not continuous connected to the internet. Also to preserve a state of certainty that all referenced files are accessible locally the concept of an TaxononomyPackage was created.

The specification also allows the inclusion of re-mappings, which provide public locations for the files within the package. This allows XBRL tools to treat the contents of the package as an offline copy of taxonomies published at an Internet location, without the need for additional configuration. 

There is no official XBRL standard for a file extension for a single set of all Taxonomy Packages.

Axiom 2:

**The file extension for a set of Taxonomy Packages will be the TAX file extension (.TAX)**

A TAX file example: The 2017 alpha banking Taxonomy, named BT11.tax

![TAX file overview](https://github.com/grauwen/XBRL-theory/blob/master/XBRL_BW_1.png)

Note that the TAX file is an ordinary zip but has a specific name because it is a complete archive which contains all traversing of the XLInk and the orginal ZIP file provided by any governmental organizations.

    BT11.tax
    |-BT_20160810_a.zip
    |-www.nltaxonomie.nl.zip
    |-www.xbrl.org.zip
    |- META-INF

Each of the zip files in the TAX file will contain the files which can be found at the URL of the given ZIP file name. 

 ![TackonomyPackage inside](https://github.com/grauwen/XBRL-theory/blob/master/XBRL_BW_2.png)

Enterprise Reporting (ER) has added a META-INF at root level to add additional information on laws.

Axiom 3: 

**Laws are an non official extension (made by EenterpriseReporting) to the XBRL taxonomy Package standard to structure the requirements on rules and reference architectures.** 

Laws are structured in XML files named **ReportingLaws.xml** and **TaxonomyLaws.xml** which is put in the META-INF directory in the root of the TAX file. Laws are a way to add rules on for example: FRIS, FRIS-NL, NTA and more additions to the XBRL standard for which there did not exist a method to store the information in the TAX file, whilst machine readable solutions require to have these additional requirements stored.

Reporting Laws (**ReportingLaws.xml**) are all the rules and options that can be set for instance level validation. Most are based on the FRIS and custom additions found in FRIS-NL or other extensions.

    <fris:options xmlns:fris="http://www.glomidco.com/xbrl/reporting-laws">
        <fris:option rule="FRIS_ITEMS_OF_TUPLE_CANNOT_BE_IN_ROOT" value="true"/>
        <fris:option rule="NL_FRIS_PRECISION_ATTR_DISALLOWED" value="true"/>
        <fris:option rule="NL_FRIS_PERIOD_TIME_DISALLOWED" value="true"/>
        <fris:option rule="NL_FRIS_PERIOD_FOREVER_DISALLOWED" value="true"/>
    </fris:options>


Note that value="" means that a value has not been set, which does not imply a true or false set, just that it will be ignored

Taxonomy Laws(**TaxonomyLaws.xml**) are all the rules and options that can be set for taxonomy validation. Most are based on the FRTA and custom additions found in FRTA-NL or other extensions.

In the TAX file there is a Taxonomy Package for example the often present www.xbrl.org.zip which contains the following directories:

    www.xbrl.org
    |-META-INF
    |-2003
    |-2005
    |-2010
    |-2014
    |-dtr
    |-lrr
    |-PWD

All the above directories contain the XLink referenced files which has been traversed and saved in the www.xbrl.org.zip package.

More interesting is to see the Catalog.xml and the taxonomypackage.xml in the META-INF directory of the Taxonomy Package (hence the package zip in the TAX file)

A Taxonomy Package can provide remapping’s that allow one URL to be substituted for another during URL resolution. The typical usage for this is to allow a public, absolute URL (typically using the "http" scheme [URI]) to be resolved to a file within a Taxonomy Package. This allows processors to use copies of published taxonomies provided by a Taxonomy Package, rather than retrieving the taxonomy files from the Internet.

Catalog.xml contains:
    <?xml version="1.0" encoding="UTF-8" standalone="no"?>
    <er:catalog xmlns:er="urn:oasis:names:tc:entity:xmlns:xml:catalog">
        <er:rewriteURI rewritePrefix="www.xbrl.org" uriStartString="http://www.xbrl.org"/>
    </er:catalog>

Remappings are specified by the inclusion of the optional catalog.xml file within the META-INF directory of a Taxonomy Package, conforming to a restricted subset of the XML Catalog specification

The catalog.xml is based on the OASIS XML catalogs standard https://www.oasis-open.org/committees/entity/spec-2001-08-06.html

The taxonomypackage.xml of the BT_20160810_a.zip Taxonomy package contains 
<?xml version="1.0" encoding="UTF-8" standalone="no"?>

<tp:taxonomyPackage xml:lang="nl" xmlns:tp="http://xbrl.org/2016/taxonomy-package"><tp:identifier>BT_20160810_a.zip</tp:identifier>

<tp:entryPoints>

<!-—only two entrypoints here for the example -->

<tp:entryPoint xmlns:tp="http://xbrl.org/CR/2015-06-10/taxonomy-package">
<tp:entryPointDocument href="taxonomie/www.sbrbanken.nl/bt11/frc/20160810.a/entrypoints/frc-rpt-krediet-prognose-periodiek-middelgroot-groot-functioneel-2016.xsd"/>
</tp:entryPoint>

<tp:entryPoint xmlns:tp="http://xbrl.org/CR/2015-06-10/taxonomy-package">
<tp:entryPointDocument href="taxonomie/www.sbrbanken.nl/bt11/frc/20160810.a/entrypoints/frc-rpt-krediet-middelgroot-groot-categoriaal-2016.xsd"/></tp:entryPoint>
</tp:entryPoints>

</tp:taxonomyPackage>

The taxonomyPackage.xml file MUST be an XML file [XML] with a root element of <tp:taxonomyPackage> , and MUST conform to the taxonomy-package.xsd schema

 
See that in the taxonomypackage.xml all the links to the entrypoint in the Taxonomy Package are defined. Before this XBRL Taxonomy Package standard it was difficult to find the EntryPoints (or present the EntryPoints in software) , that problem has been solved.

TODO <<define and explain an entrypoint in more detail>>

The TAX file could be extended with additional references for versioning purposes 
This has not been implemented in the ER XBRL Processor

A Taxonomy Package MAY optionally provide a list of references to XBRL Versioning Reports, which provide information about the differences between the current taxonomy and other taxonomies




Reader remember: The base of working with XBRL is the TAX file containing the set of XBRL Meta Data definitions, which we call a Taxonomy
