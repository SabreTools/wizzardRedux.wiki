Below are instructions on how to add an "import class" to both the web and desktop versions. An "import class" is used here in terms of a set of DATs that need special handling. Notable examples of pre-existing import classes are: TOSEC, Redump, and No-Intro.

### Steps

0. Unless otherwise specified, try to keep all names and mappings in alphabetical order
1. If the filename pattern for your DATs is not already represented, include it under "Regex File Name Patterns"
    1. If it overlaps with an existing pattern, check to see if that pattern will work for your needs
    2. Otherwise, make sure it has enough distinct literals that it will not interfere with the other pattern
2. Check if your filename includes the correct system and source.
    1. If it does, make sure to include the correct capture groups in the filename regex
    2. If it doesn't, create a new remapping:
        1. If you are adding it to the desktop version:
            1. Create an XML file in the Mappings folder with the name of your mapping class
            2. Create a new dictionary in Remapping.cs and add the class to the list of dicts
            3. Populate the XML file according to the other remappers
        2. If you are adding it to the web version:
            1. Create a new array in remapping.php
            2. Populate the array according to the other arrays there
            3. Add the array to the list of globals under import_dat
3. If your filename includes the date that is not already represented, include it under "Regex Date Patterns"
4. (**Desktop**) Include your new class under the _DatType_ enum (add to the end, do not insert)
5. Add an extra "else if" (**Desktop**) or "elseif" (**Web**) under the "Determine which dattype we have" of the _Import_ method (**Desktop**) or _import_dat_ function (**Web**)
    1. Follow the pattern of the other classes to make sure there are no issues
6. Under "switch (type)" create a new case for your class
    1. If it requires remapping, see _NoIntro_ for a design pattern
    2. If it requires a date to be created from modified time, see _TruRip_
    3. If it doesn't require either, see Custom for a design pattern
7. You should be done! Unless your DAT is of a custom format, it should be taken care of on import.
    1. If custom handling is needed on import, look for "_SuperDAT_" for an example