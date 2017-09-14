# DAT File Formats

This page contains information about the various DAT file formats that are available. Currently, the AttractMode, ClrMamePro, Logiqx, MAME Listroms, MAME Listxml, OfflineList, RomCenter, SabreDAT, SFV (and related), and Standarized CSV/TSV formats are fully supported in SabreTools.

## AttractMode Format

[AttractMode](http://attractmode.org/) is an emulator frontend that allows an end user to set up multiple emulators for easy access. For some reason, AttractMode has its own DAT format that is CSV-derived, with fields that strongly mirror MAME listxml. Here is the current list of fields in the order that they are parsed:

	game name, game description, emulator name / filename, cloneof, year, manufacturer, category, players, rotation, control, status, displaycount, displaytype, alt romname, alt title, extra, buttons

All of these are the column names that should be the first line of the DAT, with the exception of "emulator name / filename" where EITHER "emulator name" or "filename" will be recognized, but not both.

## ClrMamePro Format

The [ClrMamePro](https://mamedev.emulab.it/clrmamepro/) DAT format is considered to be easy to manually edit and create because of its straightforward syntax. However, because it is proprietary, a custom parser has to be written for it. All information below is sourced from [http://www.logiqx.com/DatFAQs/CMPro.php](http://www.logiqx.com/DatFAQs/CMPro.php)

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

Originally based on work by [Logiqx](http://www.logiqx.com/), this file format that uses XML instead of the proprietary ClrMamePro format. This makes parsing it much easier since it can be read by any XML parser and requires a strict format to be followed. However, this same structure makes it difficult to add information to or create by hand since each item has to be wrapped in the proper XML tags. Also note that the newer versions of the RomCenter DAT format use this as a basis and can be used interchangeably.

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

In more recent builds of [MAME](http://mamedev.org/), it is possible to run the command `mame.exe -listroms` and have it output a human-readable format that shows what files are needed for a given game. This tends to be the only way that this type of file is generated and for good reason: it is probably the worst type of file to parse for a program even though it is well-structured. The only things included in this are the file names, their CRC and SHA-1 (if available) followed by some basic text for bad and missing dumps. For the sake of being complete, here is an example of a properly created MAME Listroms file. Note the complete absence of a header.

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

## MAME List XML Format

Due to the need to document an exceedingly high number of different pieces of data, [MAME](http://mamedev.org/) uses their own version of an XML DAT format to store their information. Nearly every version supports outputting this by running `mame.exe -listxml` or by looking at the software list DATs included in the **hash** folder. There are some parts that are similar and compatible with the Logiqx XML format, but overall, they should not be considered 100% interchangeable. 

	<!-- DTD normally goes here, see next section for more details -->
	<mame build="0.189 (mame0189)" debug="no" mameconfig="10">
		<machine name="005" sourcefile="segag80r.cpp" sampleof="005">
			<description>005</description>
			<year>1981</year>
			<manufacturer>Sega</manufacturer>
			<rom name="1346b.cpu-u25" size="2048" crc="8e68533e" sha1="a257c556d31691068ed5c991f1fb2b51da4826db" region="maincpu" offset="0"/>
			<rom name="5092.prom-u1" size="2048" crc="29e10a81" sha1="c4b4e6c75bcf276e53f39a456d8d633c83dcf485" region="maincpu" offset="800"/>
			<rom name="5093.prom-u2" size="2048" crc="e1edc3df" sha1="4f593546bbb0f50850dc6286cb514af6831c27a7" region="maincpu" offset="1000"/>
			<rom name="5094.prom-u3" size="2048" crc="995773bb" sha1="98dd826527853bc031edfb9a821778cc3e906150" region="maincpu" offset="1800"/>
			<rom name="5095.prom-u4" size="2048" crc="f887f575" sha1="de96573a91b60b090b1f441f1410ecad63c9467c" region="maincpu" offset="2000"/>
			<rom name="5096.prom-u5" size="2048" crc="5545241e" sha1="ee504ccaab469100137717341a1b461175ff792d" region="maincpu" offset="2800"/>
			<rom name="5097.prom-u6" size="2048" crc="428edb54" sha1="4f3df6017068d939014a8f638f28e3228acb7add" region="maincpu" offset="3000"/>
			<rom name="5098.prom-u7" size="2048" crc="5bcb9d63" sha1="c0c91bc9f75ad88a6e15c554a980d5c075725fe8" region="maincpu" offset="3800"/>
			<rom name="5099.prom-u8" size="2048" crc="0ea24ba3" sha1="95a30c9b63ef1c346df0da71af3fdecd1a75cb8f" region="maincpu" offset="4000"/>
			<rom name="5100.prom-u9" size="2048" crc="a79af131" sha1="0ba34130174e196015bc9b9c135c420209dfd524" region="maincpu" offset="4800"/>
			<rom name="5101.prom-u10" size="2048" crc="8a1cdae0" sha1="f7c617f9bdb7818e6069a981d0c8820deade134c" region="maincpu" offset="5000"/>
			<rom name="5102.prom-u11" size="2048" crc="70826a15" sha1="a86322d0e8a88534e9b78dcde42ae4c441276913" region="maincpu" offset="5800"/>
			<rom name="5103.prom-u12" size="2048" crc="7f80c5b0" sha1="00748cd5fc7f75fdca194e748524d406c006296d" region="maincpu" offset="6000"/>
			<rom name="5104.prom-u13" size="2048" crc="0140930e" sha1="f8ef894c46d3663bd89d2d817675a67075d3e0d6" region="maincpu" offset="6800"/>
			<rom name="5105.prom-u14" size="2048" crc="17807a05" sha1="bd99f5beab0155f6e4d2fab2fa5f4e147c5730d5" region="maincpu" offset="7000"/>
			<rom name="5106.prom-u15" size="2048" crc="c7cdfa9d" sha1="6ab7adc60ac7bb53a7175e8de51924008737c9ac" region="maincpu" offset="7800"/>
			<rom name="5107.prom-u16" size="2048" crc="95f8a2e6" sha1="89c92e000b3e1630380db779370cf9f5b13e5719" region="maincpu" offset="8000"/>
			<rom name="5108.prom-u17" size="2048" crc="d371cacd" sha1="8f2cdcc0b4e3b77e0958d257e37accefc5749cde" region="maincpu" offset="8800"/>
			<rom name="5109.prom-u18" size="2048" crc="48a20617" sha1="5b4bc3beda0404ff0a61bb42751b87f71817f363" region="maincpu" offset="9000"/>
			<rom name="5110.prom-u19" size="2048" crc="7d26111a" sha1="a6d3652ae606a5b75026e524c9d6aaa78300741e" region="maincpu" offset="9800"/>
			<rom name="5111.prom-u20" size="2048" crc="a888e175" sha1="4c0af94441bf51dfc852372a5b90d0830df81363" region="maincpu" offset="a000"/>
			<rom name="epr-1286.sound-16" size="2048" crc="fbe0d501" sha1="bfa277689790f835d8a43be4beee0581e1096bcc" region="005" offset="0"/>
			<rom name="6331.sound-u8" size="32" crc="1d298cb0" sha1="bb0bb62365402543e3154b9a77be9c75010e6abc" status="baddump" region="proms" offset="0"/>
			<device_ref name="z80"/>
			<device_ref name="gfxdecode"/>
			<device_ref name="palette"/>
			<device_ref name="screen"/>
			<device_ref name="speaker"/>
			<device_ref name="i8255"/>
			<device_ref name="samples"/>
			<device_ref name="sega005_sound"/>
			<sample name="lexplode"/>
			<sample name="sexplode"/>
			<sample name="dropbomb"/>
			<sample name="shoot"/>
			<sample name="missile"/>
			<sample name="helicopt"/>
			<sample name="whistle"/>
			<chip type="cpu" tag="maincpu" name="Z80" clock="3867000"/>
			<chip type="audio" tag="speaker" name="Speaker"/>
			<chip type="audio" tag="samples" name="Samples"/>
			<chip type="audio" tag="005" name="Sega 005 Audio Custom"/>
			<display tag="screen" type="raster" rotate="270" width="256" height="224" refresh="59.998138" pixclock="5156000" htotal="328" hbend="0" hbstart="256" vtotal="262" vbend="0" vbstart="224" />
			<sound channels="1"/>
			<input players="2" coins="2" service="yes">
				<control type="joy" player="1" buttons="1" ways="4"/>
				<control type="joy" player="2" buttons="1" ways="4"/>
			</input>
			<dipswitch name="Coin A" tag="D1D0" mask="15">
				<diplocation name="SW2" number="8"/>
				<diplocation name="SW2" number="7"/>
				<diplocation name="SW2" number="6"/>
				<diplocation name="SW2" number="5"/>
				<dipvalue name="4 Coins/1 Credit" value="0"/>
				<dipvalue name="3 Coins/1 Credit" value="1"/>
				<dipvalue name="2 Coins/1 Credit" value="2"/>
				<dipvalue name="2 Coins/1 Credit 5/3 6/4" value="9"/>
				<dipvalue name="2 Coins/1 Credit 4/3" value="10"/>
				<dipvalue name="1 Coin/1 Credit" value="3" default="yes"/>
				<dipvalue name="1 Coin/1 Credit 5/6" value="11"/>
				<dipvalue name="1 Coin/1 Credit 4/5" value="12"/>
				<dipvalue name="1 Coin/1 Credit 2/3" value="13"/>
				<dipvalue name="1 Coin/2 Credits" value="4"/>
				<dipvalue name="1 Coin/2 Credits 5/11" value="14"/>
				<dipvalue name="1 Coin/2 Credits 4/9" value="15"/>
				<dipvalue name="1 Coin/3 Credits" value="5"/>
				<dipvalue name="1 Coin/4 Credits" value="6"/>
				<dipvalue name="1 Coin/5 Credits" value="7"/>
				<dipvalue name="1 Coin/6 Credits" value="8"/>
			</dipswitch>
			<dipswitch name="Coin B" tag="D1D0" mask="240">
				<diplocation name="SW2" number="4"/>
				<diplocation name="SW2" number="3"/>
				<diplocation name="SW2" number="2"/>
				<diplocation name="SW2" number="1"/>
				<dipvalue name="4 Coins/1 Credit" value="0"/>
				<dipvalue name="3 Coins/1 Credit" value="16"/>
				<dipvalue name="2 Coins/1 Credit" value="32"/>
				<dipvalue name="2 Coins/1 Credit 5/3 6/4" value="144"/>
				<dipvalue name="2 Coins/1 Credit 4/3" value="160"/>
				<dipvalue name="1 Coin/1 Credit" value="48" default="yes"/>
				<dipvalue name="1 Coin/1 Credit 5/6" value="176"/>
				<dipvalue name="1 Coin/1 Credit 4/5" value="192"/>
				<dipvalue name="1 Coin/1 Credit 2/3" value="208"/>
				<dipvalue name="1 Coin/2 Credits" value="64"/>
				<dipvalue name="1 Coin/2 Credits 5/11" value="224"/>
				<dipvalue name="1 Coin/2 Credits 4/9" value="240"/>
				<dipvalue name="1 Coin/3 Credits" value="80"/>
				<dipvalue name="1 Coin/4 Credits" value="96"/>
				<dipvalue name="1 Coin/5 Credits" value="112"/>
				<dipvalue name="1 Coin/6 Credits" value="128"/>
			</dipswitch>
			<dipswitch name="Lives" tag="D3D2" mask="3">
				<diplocation name="SW1" number="8"/>
				<diplocation name="SW1" number="7"/>
				<dipvalue name="3" value="0" default="yes"/>
				<dipvalue name="4" value="2"/>
				<dipvalue name="5" value="1"/>
				<dipvalue name="6" value="3"/>
			</dipswitch>
			<dipswitch name="Cabinet" tag="D3D2" mask="4">
				<diplocation name="SW1" number="6"/>
				<dipvalue name="Upright" value="4" default="yes"/>
				<dipvalue name="Cocktail" value="0"/>
			</dipswitch>
			<dipswitch name="Unused" tag="D3D2" mask="8">
				<diplocation name="SW1" number="5"/>
				<dipvalue name="Off" value="8" default="yes"/>
				<dipvalue name="On" value="0"/>
			</dipswitch>
			<dipswitch name="Unused" tag="D3D2" mask="16">
				<diplocation name="SW1" number="4"/>
				<dipvalue name="Off" value="16" default="yes"/>
				<dipvalue name="On" value="0"/>
			</dipswitch>
			<dipswitch name="Unused" tag="D3D2" mask="32">
				<diplocation name="SW1" number="3"/>
				<dipvalue name="Off" value="32" default="yes"/>
				<dipvalue name="On" value="0"/>
			</dipswitch>
			<dipswitch name="Unused" tag="D3D2" mask="64">
				<diplocation name="SW1" number="2"/>
				<dipvalue name="Off" value="64" default="yes"/>
				<dipvalue name="On" value="0"/>
			</dipswitch>
			<dipswitch name="Unused" tag="D3D2" mask="128">
				<diplocation name="SW1" number="1"/>
				<dipvalue name="Off" value="128" default="yes"/>
				<dipvalue name="On" value="0"/>
			</dipswitch>
			<port tag=":D1D0">
			</port>
			<port tag=":D3D2">
			</port>
			<port tag=":D5D4">
			</port>
			<port tag=":D7D6">
			</port>
			<port tag=":FC">
			</port>
			<port tag=":SERVICESW">
			</port>
			<driver status="imperfect" emulation="good" color="good" sound="imperfect" graphic="good" savestate="unsupported"/>
			<feature type="sound" status="imperfect"/>
		</machine>
	</mame>

Below is the DTD as included at the top of every Listxml generated DAT including the one above

	<!DOCTYPE mame [
	<!ELEMENT mame (machine+)>
		<!ATTLIST mame build CDATA #IMPLIED>
		<!ATTLIST mame debug (yes|no) "no">
		<!ATTLIST mame mameconfig CDATA #REQUIRED>
		<!ELEMENT machine (description, year?, manufacturer?, biosset*, rom*, disk*, device_ref*, sample*, chip*, display*, sound?, input?, dipswitch*, configuration*, port*, adjuster*, driver?, feature*, device*, slot*, softwarelist*, ramoption*)>
			<!ATTLIST machine name CDATA #REQUIRED>
			<!ATTLIST machine sourcefile CDATA #IMPLIED>
			<!ATTLIST machine isbios (yes|no) "no">
			<!ATTLIST machine isdevice (yes|no) "no">
			<!ATTLIST machine ismechanical (yes|no) "no">
			<!ATTLIST machine runnable (yes|no) "yes">
			<!ATTLIST machine cloneof CDATA #IMPLIED>
			<!ATTLIST machine romof CDATA #IMPLIED>
			<!ATTLIST machine sampleof CDATA #IMPLIED>
			<!ELEMENT description (#PCDATA)>
			<!ELEMENT year (#PCDATA)>
			<!ELEMENT manufacturer (#PCDATA)>
			<!ELEMENT biosset EMPTY>
				<!ATTLIST biosset name CDATA #REQUIRED>
				<!ATTLIST biosset description CDATA #REQUIRED>
				<!ATTLIST biosset default (yes|no) "no">
			<!ELEMENT rom EMPTY>
				<!ATTLIST rom name CDATA #REQUIRED>
				<!ATTLIST rom bios CDATA #IMPLIED>
				<!ATTLIST rom size CDATA #REQUIRED>
				<!ATTLIST rom crc CDATA #IMPLIED>
				<!ATTLIST rom sha1 CDATA #IMPLIED>
				<!ATTLIST rom merge CDATA #IMPLIED>
				<!ATTLIST rom region CDATA #IMPLIED>
				<!ATTLIST rom offset CDATA #IMPLIED>
				<!ATTLIST rom status (baddump|nodump|good) "good">
				<!ATTLIST rom optional (yes|no) "no">
			<!ELEMENT disk EMPTY>
				<!ATTLIST disk name CDATA #REQUIRED>
				<!ATTLIST disk sha1 CDATA #IMPLIED>
				<!ATTLIST disk merge CDATA #IMPLIED>
				<!ATTLIST disk region CDATA #IMPLIED>
				<!ATTLIST disk index CDATA #IMPLIED>
				<!ATTLIST disk writable (yes|no) "no">
				<!ATTLIST disk status (baddump|nodump|good) "good">
				<!ATTLIST disk optional (yes|no) "no">
			<!ELEMENT device_ref EMPTY>
				<!ATTLIST device_ref name CDATA #REQUIRED>
			<!ELEMENT sample EMPTY>
				<!ATTLIST sample name CDATA #REQUIRED>
			<!ELEMENT chip EMPTY>
				<!ATTLIST chip name CDATA #REQUIRED>
				<!ATTLIST chip tag CDATA #IMPLIED>
				<!ATTLIST chip type (cpu|audio) #REQUIRED>
				<!ATTLIST chip clock CDATA #IMPLIED>
			<!ELEMENT display EMPTY>
				<!ATTLIST display tag CDATA #IMPLIED>
				<!ATTLIST display type (raster|vector|lcd|unknown) #REQUIRED>
				<!ATTLIST display rotate (0|90|180|270) #IMPLIED>
				<!ATTLIST display flipx (yes|no) "no">
				<!ATTLIST display width CDATA #IMPLIED>
				<!ATTLIST display height CDATA #IMPLIED>
				<!ATTLIST display refresh CDATA #REQUIRED>
				<!ATTLIST display pixclock CDATA #IMPLIED>
				<!ATTLIST display htotal CDATA #IMPLIED>
				<!ATTLIST display hbend CDATA #IMPLIED>
				<!ATTLIST display hbstart CDATA #IMPLIED>
				<!ATTLIST display vtotal CDATA #IMPLIED>
				<!ATTLIST display vbend CDATA #IMPLIED>
				<!ATTLIST display vbstart CDATA #IMPLIED>
			<!ELEMENT sound EMPTY>
				<!ATTLIST sound channels CDATA #REQUIRED>
			<!ELEMENT input (control*)>
				<!ATTLIST input service (yes|no) "no">
				<!ATTLIST input tilt (yes|no) "no">
				<!ATTLIST input players CDATA #REQUIRED>
				<!ATTLIST input coins CDATA #IMPLIED>
				<!ELEMENT control EMPTY>
					<!ATTLIST control type CDATA #REQUIRED>
					<!ATTLIST control player CDATA #IMPLIED>
					<!ATTLIST control buttons CDATA #IMPLIED>
					<!ATTLIST control reqbuttons CDATA #IMPLIED>
					<!ATTLIST control minimum CDATA #IMPLIED>
					<!ATTLIST control maximum CDATA #IMPLIED>
					<!ATTLIST control sensitivity CDATA #IMPLIED>
					<!ATTLIST control keydelta CDATA #IMPLIED>
					<!ATTLIST control reverse (yes|no) "no">
					<!ATTLIST control ways CDATA #IMPLIED>
					<!ATTLIST control ways2 CDATA #IMPLIED>
					<!ATTLIST control ways3 CDATA #IMPLIED>
			<!ELEMENT dipswitch (diplocation*, dipvalue*)>
				<!ATTLIST dipswitch name CDATA #REQUIRED>
				<!ATTLIST dipswitch tag CDATA #REQUIRED>
				<!ATTLIST dipswitch mask CDATA #REQUIRED>
				<!ELEMENT diplocation EMPTY>
					<!ATTLIST diplocation name CDATA #REQUIRED>
					<!ATTLIST diplocation number CDATA #REQUIRED>
					<!ATTLIST diplocation inverted (yes|no) "no">
				<!ELEMENT dipvalue EMPTY>
					<!ATTLIST dipvalue name CDATA #REQUIRED>
					<!ATTLIST dipvalue value CDATA #REQUIRED>
					<!ATTLIST dipvalue default (yes|no) "no">
			<!ELEMENT configuration (conflocation*, confsetting*)>
				<!ATTLIST configuration name CDATA #REQUIRED>
				<!ATTLIST configuration tag CDATA #REQUIRED>
				<!ATTLIST configuration mask CDATA #REQUIRED>
				<!ELEMENT conflocation EMPTY>
					<!ATTLIST conflocation name CDATA #REQUIRED>
					<!ATTLIST conflocation number CDATA #REQUIRED>
					<!ATTLIST conflocation inverted (yes|no) "no">
				<!ELEMENT confsetting EMPTY>
					<!ATTLIST confsetting name CDATA #REQUIRED>
					<!ATTLIST confsetting value CDATA #REQUIRED>
					<!ATTLIST confsetting default (yes|no) "no">
			<!ELEMENT port (analog*)>
				<!ATTLIST port tag CDATA #REQUIRED>
				<!ELEMENT analog EMPTY>
					<!ATTLIST analog mask CDATA #REQUIRED>
			<!ELEMENT adjuster EMPTY>
				<!ATTLIST adjuster name CDATA #REQUIRED>
				<!ATTLIST adjuster default CDATA #REQUIRED>
			<!ELEMENT driver EMPTY>
				<!ATTLIST driver status (good|imperfect|preliminary) #REQUIRED>
				<!ATTLIST driver emulation (good|imperfect|preliminary) #REQUIRED>
				<!ATTLIST driver color (good|imperfect|preliminary) #REQUIRED>
				<!ATTLIST driver sound (good|imperfect|preliminary) #REQUIRED>
				<!ATTLIST driver graphic (good|imperfect|preliminary) #REQUIRED>
				<!ATTLIST driver cocktail (good|imperfect|preliminary) #IMPLIED>
				<!ATTLIST driver protection (good|imperfect|preliminary) #IMPLIED>
				<!ATTLIST driver savestate (supported|unsupported) #REQUIRED>
			<!ELEMENT feature EMPTY>
				<!ATTLIST feature type (protection|palette|graphics|sound|controls|keyboard|mouse|microphone|camera|disk|printer|lan|wan|timing) #REQUIRED>
				<!ATTLIST feature status (unemulated|imperfect) #IMPLIED>
				<!ATTLIST feature overall (unemulated|imperfect) #IMPLIED>
			<!ELEMENT device (instance*, extension*)>
				<!ATTLIST device type CDATA #REQUIRED>
				<!ATTLIST device tag CDATA #IMPLIED>
				<!ATTLIST device fixed_image CDATA #IMPLIED>
				<!ATTLIST device mandatory CDATA #IMPLIED>
				<!ATTLIST device interface CDATA #IMPLIED>
				<!ELEMENT instance EMPTY>
					<!ATTLIST instance name CDATA #REQUIRED>
					<!ATTLIST instance briefname CDATA #REQUIRED>
				<!ELEMENT extension EMPTY>
					<!ATTLIST extension name CDATA #REQUIRED>
			<!ELEMENT slot (slotoption*)>
				<!ATTLIST slot name CDATA #REQUIRED>
				<!ELEMENT slotoption EMPTY>
					<!ATTLIST slotoption name CDATA #REQUIRED>
					<!ATTLIST slotoption devname CDATA #REQUIRED>
					<!ATTLIST slotoption default (yes|no) "no">
			<!ELEMENT softwarelist EMPTY>
				<!ATTLIST softwarelist name CDATA #REQUIRED>
				<!ATTLIST softwarelist status (original|compatible) #REQUIRED>
				<!ATTLIST softwarelist filter CDATA #IMPLIED>
			<!ELEMENT ramoption (#PCDATA)>
				<!ATTLIST ramoption default CDATA #IMPLIED>
	]>

The absolutely incredible number of options that any given item can have shows just how many different machine types this DAT format supports. Only MAME and similar projects currently create this DAT format due to most of the fields and options being unnecessary for other applications

## OfflineList XML Format

Yet another XML-based format was used by the mostly-defunct file manager [OfflineList](http://offlinelist.free.fr/) and is wholly incompatible with other XML formats. This format is unique in a few ways that make it more desirable for frontends and scene releases: it includes information about screenshots, release info, emulation info, and allows for multiple file extensions. A major downside is that it only relies on the CRC hash for included files which makes it more prone to incorrect matches. At the time of this writing, I have been unable to find a proper DTD or XSD for the format, but the following example should suffice for now.

	<?xml version="1.0" encoding="UTF-8" standalone="no"?>
	<dat xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="datas.xsd">
		<configuration>
			<datName>DATNAME</datName>
			<datVersion>VERSION</datVersion>
			<system>CONSOLE</system>
			<screenshotsWidth>1024</screenshotsWidth>
			<screenshotsHeight>768</screenshotsHeight>
			<infos>
				<title visible="false" inNamingOption="true" default="false"/>
				<location visible="true" inNamingOption="true" default="true"/>
				<publisher visible="true" inNamingOption="true" default="true"/>
				<sourceRom visible="true" inNamingOption="true" default="true"/>
				<saveType visible="true" inNamingOption="true" default="true"/>
				<romSize visible="true" inNamingOption="true" default="true"/>
				<releaseNumber visible="true" inNamingOption="true" default="false"/>
				<languageNumber visible="true" inNamingOption="true" default="false"/>
				<comment visible="true" inNamingOption="true" default="false"/>
				<romCRC visible="true" inNamingOption="true" default="true"/>
				<im1CRC visible="true" inNamingOption="false" default="false"/>
				<im2CRC visible="true" inNamingOption="false" default="false"/>
				<languages visible="true" inNamingOption="true" default="true"/>
			</infos>
			<canOpen>
				<extension>.bin</extension>
				<extension>.img</extension>
				<extension>.dsk</extension>
			</canOpen>
			<newDat>
	 			<datVersionURL>URL_TO_VERSION_FILE</datVersionURL>
				<datURL fileName="FILENAME">URL_TO_NEWEST_VERSION</datURL>
				<imURL>URL_TO_IMAGES</imURL>
			</newDat>
			<search>
				<to value="location" default="true" auto="true"/>
				<to value="romSize" default="true" auto="false">
	                <find operation="=" value="1048576">8Mbits</find>
	                <find operation="=" value="2097152">16Mbits</find>
	                <find operation="=" value="4194304">32Mbits</find>
					<find operation="=" value="8388608">64Mbits</find>
					<find operation="=" value="16777216">128Mbits</find>
					<find operation="=" value="33554432">256Mbits</find>
					<find operation="=" value="67108864">512Mbits</find>
					<find operation="=" value="134217728">1024Mbits</find>
	                <find operation="=" value="268435456">2048Mbits</find>
	                <find operation="=" value="536870912">4096Mbits</find>
				</to>
				<to value="languages" default="true" auto="true"/>
				<to value="saveType" default="true" auto="false">
					<find operation="inNoCase" value="EEPROM - 4 kbit">Eeprom - 4 kbit</find>
					<find operation="inNoCase" value="EEPROM - 64 kbit">Eeprom - 64 kbit</find>
					<find operation="inNoCase" value="EEPROM - 512 kbit">Eeprom - 512 kbit</find>
					<find operation="inNoCase" value="FLASH - 2 mbit">Flash - 2 mbit</find>
					<find operation="inNoCase" value="FLASH - 4 mbit">Flash - 4 mbit</find>
	                <find operation="inNoCase" value="FLASH - 8 mbit">Flash - 8 mbit</find>
	                <find operation="inNoCase" value="FLASH - 64 mbit">Flash - 64 mbit</find>
					<find operation="inNoCase" value="NONE">None</find>
					<find operation="inNoCase" value="TBC">TBC</find>
				</to>
				<to value="publisher" default="true" auto="true"/>
				<to value="sourceRom" default="true" auto="true"/>
			</search>
			<romTitle>%e %n %o%m</romTitle>
		</configuration>
		<games>
			<game>
				<imageNumber>1</imageNumber>
				<releaseNumber>1</releaseNumber>
				<title>GAMENAME</title>
				<saveType>None</saveType>
				<romSize>16777216</romSize>
				<publisher>PUBLISHER</publisher>
				<location>1</location>
				<sourceRom>RELEASE</sourceRom>
				<language>2</language>
				<files>
					<romCRC extension=".bin">ABCD01234</romCRC>
				</files>
				<im1CRC>789F71C4</im1CRC>
				<im2CRC>633C8693</im2CRC>
				<comment>x001</comment>
				<duplicateID>30</duplicateID>
			</game>
		</games>
		<gui>
			<images width="478" height="386">
				<image x="0" y="0" width="214" height="384"/>
				<image x="220" y="0" width="256" height="384"/>
			</images>
		</gui>
	</dat>

There are not many file managers that still use this format, though as previously mentioned, there are some emulators and frontends that use its advanced features. SabreTools can read and partially write to this format.

## RomCenter Format

The [RomCenter](http://www.romcenter.com/) DAT format is not like most of the others since it is derived from standard INI files, but has a strict set of sections and possible name/value pairs. Similar to the ClrMamePro format above, it is meant to be easily created and edited manually but is more easily parsed (in theory) due to the standardized INI format that it follows. The only caveat is that individual file information lines use a special deliminating character (¬) that makes manual editing tricky unless you have that to hand. 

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