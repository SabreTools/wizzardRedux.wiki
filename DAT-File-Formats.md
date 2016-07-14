This page contains information about the various DAT file formats that are available. Currently, the ClrMamePro, Logiqx, MAME Software List, and RomCenter formats are supported for DAT import and ClrMamePro, Logiqx, RomCenter, and SabreDAT for output.

## ClrMamePro Format

The ClrMamePro DAT format is considered to be easy to manually edit and create because of its straightforward syntax. However, because it it proprietary, a custom parser has to be written for it. WoD originally created all DATs in this format so they would be universally compatible. All information below is sourced from [http://www.logiqx.com/DatFAQs/CMPro.php](http://www.logiqx.com/DatFAQs/CMPro.php)

    clrmamepro (
        name "DATNAME"
        description "DESCRIPTION"
        version "VERSION"
        comment "COMMENT"
        author "The Wizard of DATz"
        forcemerging none|split|full
        forcezipping yes|no
    )

    game (
        name "NAME"
        romof "ROMPARENT"
        cloneof "CLONEPARENT"
        description "DESCRIPTION"
        year YEAR
        manufacturer "MANUFACTURER"
        rom ( name "ROMNAME" merge "PARENTROM" size SIZE crc CRC md5 MD5 sha1 SHA1 )
        disk ( name "DISKNAME" md5 MD5 sha1 SHA1 )
        sampleof "SAMPLE PARENT"
        sample 1.wav
        sample2.wav
    )
    
    resource (
        name "NAME"
        description "DESCRIPTION"
        year YEAR
        rom ( name "ROMNAME" size SIZE crc CRC md5 MD5 sha1 SHA1 )
    )

## Logiqx XML Format

More recently, Logiqx created a new file format that uses XML instead of the proprietary ClrMamePro format. This makes parsing it much easier since it can be read by any XML parser and requires a strict format to be followed. However, the structured format makes it difficult to add information to or create a DAT since each item has to be wrapped in the proper XML tags.

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE datafile PUBLIC "-//Logiqx//DTD ROM Management Datafile//EN" "http://www.logiqx.com/Dats/datafile.dtd">

	<datafile build="" debug="no|yes">
		<header>
			<name>REQUIRED</name>
			<description>REQUIRED</description>
			<category></category>
			<version>REQUIRED</version>
			<date></date>
			<author>REQUIRED</author>
			<email></email>
			<homepage></homepage>
			<url></url>
			<comment></comment>
			<clrmamepro header="" forcemerging="split|none|full" forcenodump="obsolete|required|ignore" forcepacking="zip|unzip" />
			<romcenter plugin="" rommode="split|merged|unmerged" biosmode="split|merged|unmerged" samplemode="merged|unmerged" lockrommode="no|yes" lockbiosmode="no|yes" locksamplemode="no|yes" />
		</header>
	
		<game name="REQUIRED, MULTIPLE game ALLOWED" sourcefile="" isbios="no|yes" cloneof="" romof="" sampleof="" board="" rebuildto="">
			<comment>MULTIPLE ALLOWED</comment>
			<description>REQUIRED</description>
			<year></year>
			<manufacturer></manufacturer>
			<release name="REQUIRED, MULTIPLE release ALLOWED" region="REQUIRED" language="REQUIRED" date="REQUIRED" default="no|yes" />
			<biosset name="REQUIRED, MULTIPLE biosset ALLOWED" description="REQUIRED" default="no|yes" />
			<rom name="REQUIRED, MULTIPLE rom ALLOWED" size="REQUIRED" crc="" sha1="" md5="" merge="" status="good|baddump|nodump|verified" date="" />
			<disk name="REQUIRED, MULTIPLE disk ALLOWED" sha1="" md5="" merge="" status="good|baddump|nodump|verified" />
			<sample name="REQUIRED, MULTIPLE sample ALLOWED" />
			<archive name="REQUIRED, MULTIPLE archive ALLOWED" />
		</game>
	</datafile>

The above XML DAT is based directly on the official DTD, as mirrored below:

	<!--
	   ROM Management Datafile - DTD

	   For further information, see: http://www.logiqx.com/

	   This DTD module is identified by the PUBLIC and SYSTEM identifiers:

	   PUBLIC "-//Logiqx//DTD ROM Management Datafile//EN"
	   SYSTEM "http://www.logiqx.com/Dats/datafile.dtd"

	   $Revision: 1.5 $
	   $Date: 2008/10/28 21:39:16 $

	-->

	<!ELEMENT datafile (header?, game+)>
		<!ATTLIST datafile build CDATA #IMPLIED>
		<!ATTLIST datafile debug (yes|no) "no">
		<!ELEMENT header (name, description, category?, version, date?, author, email?, homepage?, url?, comment?, clrmamepro?, romcenter?)>
			<!ELEMENT name (#PCDATA)>
			<!ELEMENT description (#PCDATA)>
			<!ELEMENT category (#PCDATA)>
			<!ELEMENT version (#PCDATA)>
			<!ELEMENT date (#PCDATA)>
			<!ELEMENT author (#PCDATA)>
			<!ELEMENT email (#PCDATA)>
			<!ELEMENT homepage (#PCDATA)>
			<!ELEMENT url (#PCDATA)>
			<!ELEMENT comment (#PCDATA)>
			<!ELEMENT clrmamepro EMPTY>
				<!ATTLIST clrmamepro header CDATA #IMPLIED>
				<!ATTLIST clrmamepro forcemerging (none|split|full) "split">
				<!ATTLIST clrmamepro forcenodump (obsolete|required|ignore) "obsolete">
				<!ATTLIST clrmamepro forcepacking (zip|unzip) "zip">
			<!ELEMENT romcenter EMPTY>
				<!ATTLIST romcenter plugin CDATA #IMPLIED>
				<!ATTLIST romcenter rommode (merged|split|unmerged) "split">
				<!ATTLIST romcenter biosmode (merged|split|unmerged) "split">
				<!ATTLIST romcenter samplemode (merged|unmerged) "merged">
				<!ATTLIST romcenter lockrommode (yes|no) "no">
				<!ATTLIST romcenter lockbiosmode (yes|no) "no">
				<!ATTLIST romcenter locksamplemode (yes|no) "no">
		<!ELEMENT game (comment*, description, year?, manufacturer?, release*, biosset*, rom*, disk*, sample*, archive*)>
			<!ATTLIST game name CDATA #REQUIRED>
			<!ATTLIST game sourcefile CDATA #IMPLIED>
			<!ATTLIST game isbios (yes|no) "no">
			<!ATTLIST game cloneof CDATA #IMPLIED>
			<!ATTLIST game romof CDATA #IMPLIED>
			<!ATTLIST game sampleof CDATA #IMPLIED>
			<!ATTLIST game board CDATA #IMPLIED>
			<!ATTLIST game rebuildto CDATA #IMPLIED>
			<!ELEMENT year (#PCDATA)>
			<!ELEMENT manufacturer (#PCDATA)>
			<!ELEMENT release EMPTY>
				<!ATTLIST release name CDATA #REQUIRED>
				<!ATTLIST release region CDATA #REQUIRED>
				<!ATTLIST release language CDATA #IMPLIED>
				<!ATTLIST release date CDATA #IMPLIED>
				<!ATTLIST release default (yes|no) "no">	
			<!ELEMENT biosset EMPTY>
				<!ATTLIST biosset name CDATA #REQUIRED>
				<!ATTLIST biosset description CDATA #REQUIRED>
				<!ATTLIST biosset default (yes|no) "no">
			<!ELEMENT rom EMPTY>
				<!ATTLIST rom name CDATA #REQUIRED>
				<!ATTLIST rom size CDATA #REQUIRED>
				<!ATTLIST rom crc CDATA #IMPLIED>
				<!ATTLIST rom sha1 CDATA #IMPLIED>
				<!ATTLIST rom md5 CDATA #IMPLIED>
				<!ATTLIST rom merge CDATA #IMPLIED>
				<!ATTLIST rom status (baddump|nodump|good|verified) "good">
				<!ATTLIST rom date CDATA #IMPLIED>
			<!ELEMENT disk EMPTY>
				<!ATTLIST disk name CDATA #REQUIRED>
				<!ATTLIST disk sha1 CDATA #IMPLIED>
				<!ATTLIST disk md5 CDATA #IMPLIED>
				<!ATTLIST disk merge CDATA #IMPLIED>
				<!ATTLIST disk status (baddump|nodump|good|verified) "good">
			<!ELEMENT sample EMPTY>
				<!ATTLIST sample name CDATA #REQUIRED>
			<!ELEMENT archive EMPTY>
				<!ATTLIST archive name CDATA #REQUIRED>

## MAME Software List XML Format

Add information about the MAME SL format: XML-derived, not wholly compatible with Logiqx

## RomCenter Format

Add information about the RomCenter format: INI-derived, uses special character for deliminating information on a line

## SabreDAT Format

This format was created by Matt Nadareski (darksabre76) due to perceived inefficiencies in existing formats. It is XML-based, not unlike Logiqx and takes many cues from it. The major difference is that it is file and folder oriented, not game and rom. This means a much more elaborate structure can be defined, similar to how RomVault creates DAT files in a SuperDAT-style format. Below is the XML schema associated with this format:

	<?xml version="1.0"?>
	<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">

	<!-- Define root DataFile element -->
	<xs:element name="datafile">
		<xs:complexType>
			<xs:sequence>
				<xs:element ref="header" minOccurs="1" maxOccurs="1"/>
				<xs:element ref="data" minOccurs="1" maxOccurs="1"/>
			</xs:sequence>
		</xs:complexType>
	</xs:element>

	<!-- Define the header element and subelements -->
	<xs:element name="header">
		<xs:complexType>
			<xs:choice maxOccurs="unbounded">
				<xs:element ref="name" minOccurs="1" maxOccurs="1"/>
				<xs:element ref="description" minOccurs="1" maxOccurs="1"/>
				<xs:element ref="version" minOccurs="0" maxOccurs="1"/>
				<xs:element ref="date" minOccurs="0" maxOccurs="1"/>
				<xs:element ref="author" minOccurs="0" maxOccurs="1"/>
				<xs:element ref="category" minOccurs="0" maxOccurs="1"/>
				<xs:element ref="comment" minOccurs="0" maxOccurs="1"/>
				<xs:element ref="flags" minOccurs="0" maxOccurs="1"/>
			</xs:choice>
		</xs:complexType>
	</xs:element>

	<xs:element name="name" type="xs:string"/>
	<xs:element name="description" type="xs:string"/>
	<xs:element name="version" type="xs:string"/>
	<xs:element name="date" type="xs:string"/>
	<xs:element name="author">
		<xs:complexType>
			<xs:simpleContent>
				<xs:extension base="xs:string">
					<xs:attribute name="email" type="xs:string"/>
					<xs:attribute name="homepage" type="xs:string"/>
					<xs:attribute name="url" type="xs:string"/>
				</xs:extension>
			</xs:simpleContent>
		</xs:complexType>
	</xs:element>
	<xs:element name="category" type="xs:string"/>
	<xs:element name="comment" type="xs:string"/>
	<xs:element name="flags">
		<xs:complexType>
			<xs:sequence>
				<xs:element ref="flag" minOccurs="0" maxOccurs="unbounded"/>
			</xs:sequence>
		</xs:complexType>
	</xs:element>
	<!-- Examples: forcemerging, forcepacking, forcenodump, header, nodump, offset... -->
	<xs:element name="flag">
		<xs:complexType>
			<xs:attribute name="name" type="xs:string" use="required"/>
			<xs:attribute name="value" type="xs:string"  use="required"/>
		</xs:complexType>
	</xs:element>

	<!-- Define the data element and subelements -->
	<xs:element name="data">
		<xs:complexType mixed="true">
			<xs:choice maxOccurs="unbounded">
				<xs:element ref="directory" minOccurs="0" maxOccurs="unbounded"/>
				<xs:element ref="file" minOccurs="0" maxOccurs="unbounded"/>
			</xs:choice>
		</xs:complexType>
	</xs:element>

	<xs:element name="file">
		<xs:complexType>
			<xs:sequence>
				<xs:element ref="flags" minOccurs="0" maxOccurs="1"/>
			</xs:sequence>
			
			<xs:attribute name="type" type="xs:string"/>
			<xs:attribute name="name" type="xs:string" use="required"/>
			<xs:attribute name="size" type="xs:integer"/>
			<xs:attribute name="crc" type="xs:string"/>
			<xs:attribute name="md5" type="xs:string"/>
			<xs:attribute name="sha1" type="xs:string"/>
		</xs:complexType>
	</xs:element>

	<xs:element name="directory">
		<xs:complexType mixed="true">
			<xs:sequence>
				<xs:element ref="flags" minOccurs="0" maxOccurs="1"/>
				<xs:choice maxOccurs="unbounded">
					<xs:element ref="file" minOccurs="0" maxOccurs="unbounded"/>
					<xs:element ref="directory" minOccurs="0" maxOccurs="unbounded"/>
				</xs:choice>
			</xs:sequence>
		
			<xs:attribute name="name" type="xs:string" use="required"/>
			<xs:attribute name="description" type="xs:string"/>
			<xs:attribute name="type" type="xs:string"/>
			<xs:attribute name="manufacturer" type="xs:integer"/>
			<xs:attribute name="system" type="xs:string"/>
		</xs:complexType>
	</xs:element>

	</xs:schema>