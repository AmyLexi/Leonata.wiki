_**Here is the READ ME for Windows - 2026 Jan**_

Leonata Script 1.7 Windows Release Notes

**Leximancer Leonata Script 1.7 is available for Windows 11 on x64 platforms.**

The following topics include


New Features
Installation
Java Usage
Help Output

**New Features**
Input CSV files are processed. Category columns are specified with the -cc or –category_columns option. Text columns are specified with the -tc or –text_columns option. The text from each text column will be tagged with the values from the category columns.

Subprojects are specified with the -sp or –subproject option. A filter, specified with the –filter option, is used to choose a subset of texts from the main project. Queries and summaries can then be produced from the subproject's subset of text.

The –list option is used to display the following information.
Meta tags with corresponding values.
Subprojects and their filter.
All input files for the main project.
Installation
Installation is from a .msi file.

Double click on the Leonata Script <version>.msi file in the Downloads folder to start the Installer.



Click More info, the following screen will appear.


Click Run anyway to start the installation.



Complete the installation of the package to the Program Files folder.

The installation adds the script to the system path, and is now available in a CMD window.



**Java Usage**

Leonata Script uses Apache Tika to parse input files in a number of [supported formats](https://tika.apache.org/2.6.0/formats.html).

By default, before reading input files, Leonata attempts to start an Apache Tika server using Java.

The installation package contains a version of Java which is run to start Apache Tika.  If there is a problem starting the contained Java, an error will be displayed and any input files will be parsed as text.

Any advice in the messages about installing Java should be ignored. Leonata will only use the contained Java. Please report any issues using the contained Java.

To process files that are text, without using Apache Tika, specify the –text_only command line option.

**Leonata Script Help**


usage: leonata [-h] [-v] [-d DIRECTORY] [-p PROJECT] [-sp SUBPROJECT]
           	[--filter COLUMN VALUES] [--delete_project] [-pc COUNT] [-cc COLUMNS]
           	[-tc COLUMNS] [-r] [--start_tika] [--text_only] [--encoding ENCODING]
           	[-os] [-q TEXT] [-f {json,text,dump}] [-ct] [--statistics]
           	[--list {meta,subprojects,files}] [--interactive] [-stc COUNT] [-ists]
           	[-isc] [-isrt] [-srtc COUNT] [-qtc COUNT] [-gt] [-sit STORIES] [-iqts]
           	[-iqc] [-iqrt] [-qrtc COUNT]
           	[input_files ...]


**Leximancer Leonata Script**


Sample commands


	Create the TEST project, by deleting existing contents, and loading input files.
	All text files in the test directory, and all pdf files below the docs directory.


    	leonata --project TEST --delete_project test\*.txt docs\**\*.pdf


	Perform a query, returning ranked text.


    	leonata -p TEST --query_text "is electrical tape safe"


	Perform a query, returning the topic structure with generative text.


    	leonata -p TEST -q "electrical tape" --include_query_topic_structure -gt


	Get the overall summary for the project, returning in text format up to
	6 summary ranked texts and the summary topic set with up to 4 topics,
	each subquery returning up to 2 topics.


    	leonata -p TEST -os -f text -srtc 6 -ists -stc 4 -qtc 2


	Create a subproject that contains a subset of the stories in the main project.
	The filter specifies the tag and a list of values for selected stories.
	The following example chooses stories in files file1.txt and file2.csv.


    	leonata -p TEST -sp SUB --filter _FILE_ file1.txt,file2.csv


	Perform a query on a subproject.


    	leonata -p TEST -sp SUB -q "what is best protection"




positional arguments:
  input_files       	Input files to read.


                    	Leonata provides Unix shell wildcard matching. An input file
                    	argument may contain *, ?, and character ranges in []. **
                    	matches any files and zero or more directories and
                    	subdirectories.
                    	Wildcard matching is performed by the shell or Leonata. To use
                    	Leonata wildcard matching, enclose input file arguments in
                    	quotes.
                    	If an input file is a directory, all unhidden files in the
                    	directory are read.


                    	An Apache Tika server is used to parse input files. If the Tika
                    	server is not running before parsing the first file, startup is
                    	attempted. The Tika server accepts many file types including
                    	pdf, docx, html, xml and plain text.


options:
  -h, --help        	Show this help message and exit.
  -v, --version     	Print version and exit.


project management:
  -d DIRECTORY, --data_directory DIRECTORY
                    	Directory to store project data, default is .leonata in the home
                    	directory.
  -p PROJECT, --project PROJECT
                    	Load or save analysis data using the project name.
  -sp SUBPROJECT, --subproject SUBPROJECT
                    	Subproject contains a subset of the stories in the main project.
                    	If specified, --project must always be specified.
  --filter COLUMN VALUES
                    	Filters to filter stories in the main project when creating a
                    	subproject. Multiple --filter arguments are allowed. Each filter
                    	is a column name followed by a comma separated list of values.
                    	For example 'Department Accounts,Engineering'.
                    	In addition to column names in CSV files, the following tag
                    	names are automatically provided by Leonata.
                    	_FILE_      	- The name of the input file.
                    	_FOLDER_0_, ... - The elements of the path to the file,
                                      	_FOLDER_0_ is the top level.
                    	_TEXT_COLUMN_   - The CSV column name where the text originated.
  --delete_project  	Delete existing project data before adding input files. For a
                    	main project will delete the main project and all subprojects.


input files:
  -pc COUNT, --paragraph_count COUNT
                    	Number of paragraphs in an input text chunk. If zero, the
                    	default, each sentence is a chunk.
  -cc COLUMNS, --category_columns COLUMNS
                    	Comma separated list of category value column names in a CSV
                    	file. If not specified, a default is chosen depending on the
                    	--text_columns value.
  -tc COLUMNS, --text_columns COLUMNS
                    	Comma separated list of text value column names in a CSV file.
                    	If not specified, a default is chosen depending on the
                    	--category_columns value.
  -r, --recursive   	Whether an input file which is a directory is recursively
                    	scanned.
  --start_tika      	Whether to start the Apache Tika server if it is not running.
                    	This option may be used with no input files.
  --text_only       	Whether to assume all input files contain just text. The Tika
                    	server is not used.
  --encoding ENCODING   Encoding to use for reading text files, used only if --text_only
                    	is specified. If not specified, an encoding is detected.


command processing:
  -os, --overall_summary
                    	Overall summary is performed.
  -q TEXT, --query_text TEXT
                    	Query is run.
  -f {json,text,dump}, --format {json,text,dump}
                    	Output in either JSON (default), plain text, or dump format.
  -ct, --classified_text
                    	Whether to show classified text for summary or query results,
                    	output as CSV.
  --statistics      	Print engine statistics before summary or query results.
  --list {meta,subprojects,files}
                    	List meta tags and values, subprojects, or input files. Multiple
                    	--list arguments are allowed.
  --interactive     	Ask user for overall summary and query text if --overall_summary
                    	or --query_text is not provided.


overall summary:
  -stc COUNT, --summary_topic_count COUNT
                    	Maximum number of topics in overall summary.
  -ists, --include_summary_topic_set
                    	Whether to include the summary topic set in the overall summary
                    	result.
  -isc, --include_summary_concepts
                    	Whether to include concept net and nodes in the overall summary
                    	result.
  -isrt, --include_summary_ranked_text
                    	Whether to include ranked text in the overall summary result. If
                    	no data is included, default is to include summary ranked text.
  -srtc COUNT, --summary_ranked_text_count COUNT
                    	Maximum number of ranked texts in the overall summary result.
                    	Default is the size of the summary topic set. If specified,
                    	--include_summary_ranked_text is assumed.


query or overall summary subquery:
  -qtc COUNT, --query_topic_count COUNT
                    	Maximum number of topics in a query result.
  -gt, --generative_text
                    	Whether generative texts are included in a query or subquery
                    	topic structure.
  -sit STORIES, --stories_in_tokenset STORIES
                    	Maximum number of verbatim texts in a query result topic.
  -iqts, --include_query_topic_structure
                    	Whether to include the topic structure in a query result.
  -iqc, --include_query_concepts
                    	Whether to include concept net and nodes in a query result.
  -iqrt, --include_query_ranked_text
                    	Whether to include ranked text in a query result. If no data is
                    	included, default is to include query ranked text.
  -qrtc COUNT, --query_ranked_text_count COUNT
                    	Maximum number of ranked text in a query result. Default is the
                    	size of the topic structure. If specified,
                    	--include_query_ranked_text is assumed.





