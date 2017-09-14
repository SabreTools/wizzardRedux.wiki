# DAT File Formats

This page contains information about the various DAT file formats that are available. Currently, the AttractMode, ClrMamePro, Logiqx, MAME Listroms, MAME Software List, OfflineList, RomCenter, SabreDAT, SFV (and related), and Standarized CSV/TSV formats are fully supported in SabreTools.

## AttractMode Format

[AttractMode](http://attractmode.org/) is an emulator frontend that allows an end user to set up multiple emulators for easy access. For some reason, AttractMode has its own DAT format that is CSV-derived, with fields that strongly mirror MAME listxml. Here is the current list of fields in the order that they are parsed:

game name, game description, emulator name / filename, cloneof, year, manufacturer, category, players, rotation, control, status, displaycount, displaytype, alt romname, alt title, extra, buttons

All of these are the column names that should be the first line of the DAT, with the exception of "emulator name / filename" where EITHER "emulator name" or "filename" will be recognized, but not both.

## ClrMamePro Format

The [https://mamedev.emulab.it/clrmamepro/](ClrMamePro) DAT format is considered to be easy to manually edit and create because of its straightforward syntax. However, because it is proprietary, a custom parser has to be written for it. All information below is sourced from [http://www.logiqx.com/DatFAQs/CMPro.php](http://www.logiqx.com/DatFAQs/CMPro.php)

    clrmamepro (
        name "DATNAME"
        description "DESCRIPTION"
        version "VERSION"
        comment "COMMENT"
        author "AUTHOR"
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

Originally based on work by Logiqx, this file format that uses XML instead of the proprietary ClrMamePro format. This makes parsing it much easier since it can be read by any XML parser and requires a strict format to be followed. However, this same structure makes it difficult to add information to or create by hand since each item has to be wrapped in the proper XML tags. Also note that the newer versions of the RomCenter DAT format use this as a basis and can be used interchangeably.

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
## MAME Listroms Format

In more recent builds of [http://mamedev.org/](MAME), it is possible to run the command `mame.exe -listroms` and have it output a human-readable format that shows what files are needed for a given game. This tends to be the only way that this type of file is generated and for good reason: it is probably the worst type of file to parse for a program even though it is well-structured. The only things included in this are the file names, their CRC and SHA-1 (if available) followed by some basic text for bad and missing dumps. For the sake of being complete, here is an example of a properly created MAME Listroms file. Note the complete absence of a header.

	ROMs required for driver "GAMEWITHROMS".
	Name                                   Size Checksum
	goodfile.1                             2048 CRC(8e68533e) SHA1(a257c556d31691068ed5c991f1fb2b51da4826db)
	badfile.u34                              32 BAD CRC(1d298cb0) SHA1(bb0bb62365402543e3154b9a77be9c75010e6abc) BAD_DUMP
	whererufile.h1                          279 NO GOOD DUMP KNOWN

	ROMs required for driver "GAMEWITHCHDS".
	Name                                   Size Checksum
	legitdisk                                   SHA1(0123456789012345678901234567890123456789)
	notsolegitdisk                              BAD SHA1(da39a3ee5e6b4b0d3255bfef95601890afd80709) BAD_DUMP
	missingdisk                                 NO GOOD DUMP KNOWN

	No ROMs required for device "INTERNALDEVICE".

One final note: As far as I am aware, SabreTools is the only program that can read from and convert to this DAT format. Not that many users will be taking advantage of this.

## MAME Software List XML Format

Add information about the MAME SL format: XML-derived, not wholly compatible with Logiqx

## OfflineList XML Format

Add information about the OfflineList format: XML-derived and nowhere near compatible with Logiqx

## RomCenter Format

The [http://www.romcenter.com/](RomCenter) DAT format is not like most of the others since it is derived from standard INI files, but has a strict set of sections and possible name/value pairs. Similar to the ClrMamePro format above, it is meant to be easily created and edited manually but is more easily parsed (in theory) due to the standardized INI format that it follows. The only caveat is that individual file information lines use a special deliminating character (¬) that makes manual editing tricky unless you have that to hand. 

The four different sections have similar usage to what can be found in all other DAT formats, with a special exception being DAT/plugin, which is unique to RomCenter. The CREDITS, DAT, and EMULATOR sections comprise of the header, which also includes the DAT/split and DAT/merge fields, which are the equivalent to `forcemerging split` and `forcemerging merge` in the other formats and are thus mutually exclusive.

Each individual game in the GAMES section are patterned off of the following format:

	¬parent name¬parent description¬game name¬game description¬rom name¬rom crc¬rom size¬romof name¬merge name¬

Every part matches to something else that would be found in the other standardized formats. Note the usage of the special character to deliminate. Also note that every line has to contain a reference to the parent set name, so be careful when editing by hand. See below for a complete example of a sample DAT in this format. All information below is sourced from [http://www.logiqx.com/DatFAQs/RomCenter.php](http://www.logiqx.com/DatFAQs/RomCenter.php).

	[CREDITS]
	author=AUTHOR
	version=VERSION
	comment=COMMENT
	email=EMAIL (only in 2.50)
	homepage=HOMEPAGE (only in 2.50)
	url=URL (only in 2.50)
	date=DATE (only in 2.50)
	
	[DAT]
	version=1.92|2.00|2.50
	plugin=|arcade.dll
	split=0|1
	merge=0|1
	
	[EMULATOR]
	refname=DATNAME
	version=DESCRIPTION
	
	[GAMES]
	¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬sv0h.bin¬86bb8cb6¬1024¬invaders¬¬
	¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬sv02.bin¬0e159534¬1024¬invaders¬¬
	¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬invaders.g¬6bfaca4a¬2048¬invaders¬invaders.g¬
	¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬invaders.f¬0ccead96¬2048¬invaders¬invaders.f¬
	¬invaders¬Space Invaders¬sisv¬Space Invaders (SV Version)¬tv04.m1¬cd2c67f6¬2048¬invaders¬¬

Note for posterity: It [http://www.romcenter.com/romcenter.xsd](appears) as though there is an updated variant of the RomCenter DAT format that is more like a blend between Logiqx XML and the MAME Listxml formats. Investigate this later.

## SabreDAT Format

This format was created due to perceived inefficiencies in existing formats though it is currently only supported by SabreTools. It is XML-based, not unlike Logiqx and takes many cues from it. The major difference is that it is file and folder oriented, not game and rom. This means a much more elaborate structure can be defined, similar to how RomVault creates DAT files in a SuperDAT-style format. It also allows for later flexibility in compatibility with other formats via the included **flags** list. Below is the XML schema associated with this format:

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
			<xs:attribute name="sha256" type="xs:string"/>
			<xs:attribute name="sha384" type="xs:string"/>
			<xs:attribute name="sha512" type="xs:string"/>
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
	
## SFV Hashing Formats

SFV files are commonly used with scene releases and include the name of the file and a simple CRC hash to compare against. Since SFV files were introduced, there have been other variants for higher-order hashes, such as MD5, SHA-1, SHA-256, SHA-384, and SHA-512. These provide a better, more secure hash to compare against, but generally does not take into account size.

These simple hashing files have an extension mirroring the hash that is being used inside, with the exception of SFV which uses CRC32. This means that an MD5 hash file would have the extension .md5, and so forth.

Below is a sample of an SFV file format:

	file.part1 0123ABCD
	file.part2 0123ABCD
	file.part3 0123ABCD
	
Below is a sample of an MD5 (and other higher order hashes):

	d41d8cd98f00b204e9800998ecf8427e file.part1
	d41d8cd98f00b204e9800998ecf8427e file.part2
	d41d8cd98f00b204e9800998ecf8427e file.part3

## Standardized CSV and TSV Formats

Comma-Separated Value (CSV) and Tab-Separated Value (TSV) files are typically used in generic data storage for numerous fields. Storing DAT data is one of the least common uses, but there is a "standardized" format that is used to convert rom data to a usable DAT. The only difference between how the data is stored in a CSV compared to a TSV is that, true to their names, commas are used to deliminate columns in a CSV while tabs are used to deliminate in a TSV. Below is a list of recognized columns in the most common order:

	file / filename / file name, internal-name, description / dat description, game name / game / machine, game description, type, rom / romname / rom name / name, disk / diskname / disk name, size, crc / crc hash, md5 / md5 hash, sha1 / sha-1 / sha1 hash / sha-1 hash, sha256 / sha-256 / sha256 hash / sha-256 hash, sha384 / sha-384 / sha384 hash / sha-384 hash, sha512 / sha-512 / sha512 hash / sha-512 hash, nodump / no dump / status / item status

Any columns that have a '/' in the name mean that these are alternate titles for that column, so only one version is required. Please note that almost any reasonable selection of columns from those below in any order will be detected by SabreTools, but in general, the order that is shown is the one that is most standard.

It is also strongly recommended that this is only used as an input format, since there are no known managers outside of SabreTools that can use this format natively.