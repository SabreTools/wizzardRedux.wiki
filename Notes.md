Plan:
	Database (Current) - 
		checksums (checksums for all files)
			parent (systems.id)
			size
			crc
			md5
			sha1
		datfiles (datfiles that have already been imported into the system)
			id [auto]
			file
			source
			manufactor
			system
			section
			version
			finish
			imported
			fixed
			missing
			total
		files (all files in the database, with unique ids for collisions)
			id [auto]
			parent
			name
			size
			crc
			md5
			sha1
			type
		games (UKNOWN, populated by a Manufactor - System combination, a normalized internal name, an ID, and a parent
			id [auto]
			parent
			name
			lowname
		systems (List of all systems... pretty self explanatory)
			id [auto]
			manufactor
			system
			
	Database (Proposed) - 
		checksums
			file (file.id)
			size
			crc
			md5
			sha1
		files
			id [auto]
			setid (games.id)
			name
			type [defaults to "rom"]
		games
			id [auto]
			system (systems.id)
			name
			source (sources.id)
		systems
			id [auto]
			manufacturer
			system
		sources
			id [auto]
			name
			lastupdated
		urls
			id (sources.id)
			url			
			
		Adding a set (without set duplication):
			this assumes you've already gotten the source ID somehow. otherwise use the bracketed code
			[
			%source% = SELECT id FROM source WHERE name=%name%
			]
		
			SELECT id FROM games WHERE system="%system%" AND name="%name%" AND source="%source%";
			if returned set is empty, then the set does not exist. assume the dropdown to add a file already populates with the correct system.id
			INSERT INTO games (system, name, source) VALUES (
				%sysid%,
				%name%,
				%sourceid%
			);
			%setid% = SELECT SCOPE_IDENTITY();
			foreach (file in game)
			{
				INSERT INTO files (set, name, type) VALUES (
					%setid%,
					%filename%,
					%type%
				);
				%fileid% = SELECT SCOPE_IDENTITY();
				INSERT INTO checksums (file, size, crc, md5, sha1) VALUES (
					%fileid%,
					%size%,
					%crc32%,
					%md5%,
					%sha1%
				);
			}
			
		Retrieving a System DAT (merged):
			this assumes you've already gotten the system ID somehow. otherwise use the bracketed code
			[
			%sysid% = SELECT id FROM systems WHERE manufacturer="%manu%" AND system="%name%"
			]
		
			SELECT games.name, games.source, files.name, files.type, checksums.crc, checksums.md5, checksums.sha1
			FROM systems
			JOIN games
			ON systems.id=games.system
			JOIN files
			ON games.id=files.set
			JOIN checksums
			ON files.id=checksums.file
			WHERE systems.id=%sysid%
			
			processing will now have to be done to determine if a file is duplicated
			
			if rom1.size == rom2.size && rom1.crc == rom2.crc && rom1.md5 == rom2.md5 && rom1.sha1 == rom2.sha1
				rom2 is a dupe of rom1
			(use this algorithm to do a "uniq" on the set of returned items, leaving only one copy)
			
			each set will have to have the name of the source attached as well so that there are no set naming collisions
			
		Retrieving a System DAT (custom):
			this assumes you've already gotten the system ID somehow. otherwise use the bracketed code
			[
			%sysid% = SELECT id FROM systems WHERE manufacturer="%manu%" AND system="%name%"
			]
			
			SELECT games.name, files.name, files.type, checksums.crc, checksums.md5, checksums.sha1
			FROM systems
			JOIN games
			ON systems.id=games.system
			JOIN files
			ON games.id=files.set
			JOIN checksums
			ON files.id=checksums.file
			WHERE systems.id=%sysid% AND games.source=%sourceid%
			
	Functionality:
		Manually (automatically) import data into the database, requiring a Manufactor/System (only to be added by admins), a source (only to be added by admins, can have 0+ urls attached to it), a setname, one or more filenames (with each having a size, crc, md5, sha1)
		Manually (automatically) detect when a new file is available from a checkable site and [automatically get all possible information about it. If the source is unclear (e.g. EAB) only] download and wait for the admin to add the file information.
		Import data from external datfiles (TOSEC, No-Intro, Redump, etc.) and validate them against the current database. (Currently importing will replace all data that is associated with that exact source).
		Generate datfiles for each manufactor/system (default merged, can by source as well)