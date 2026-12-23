# CroRIS tool

A tool for uploading publication entries to the [CroRIS](https://www.croris.hr/) database. The instructions below were tested on Ubuntu 20.04 but it should also work on other more recent Debian-based Linux distributions. The tool has been derived from an older [CROSBI tool](https://gitlab.cern.ch/CMS-IRB/crosbi) which is no longer in use.

Please note that this tool relies on the [Inspire HEP](https://inspirehep.net) database to fetch all the necessary publication data and, as such, is primarily targeting publications in branches of physics well covered by that database.

## Getting started

### Installation

```
virtualenv -p python3.8 croris-env
source croris-env/bin/activate
git clone https://github.com/ferencek/CroRIS.git
cd CroRIS
pip install -r requirements.txt
```

The next time you will need to work with the repository, you will just need to source the environment

```
source croris-env/bin/activate
cd CroRIS
```

## Running the code

### Getting the list of publications

Here is an example for Croatian authors on the CMS Collaboration publications which can be adapted to other use cases. The Bash shell is assumed.

1. Define date, current year and the year before

```
export DATE=`date "+%Y%m%d"`
export C_YEAR=`date "+%Y"`
export L_YEAR=`date -d "-1 year" "+%Y"`
```

2. Go to the [Inspire HEP](https://inspirehep.net) database and get the list of publications by using the following command

```
find a brigljevic, v and cn cms and jy ${L_YEAR}->${C_YEAR} and ps p
```

where the author (`a`), the collaboration name (`cn`) and the journal year (`jy`) fields should be changed as appropriate. Note that a year range is used here to collect any leftover publication from the previous year.

Place the pointer above the "cite all" button and select BibTeX in the drop-down list as the output format. Save the output to `list_of_papers_${L_YEAR}-${C_YEAR}.bib`

Please note that the returned list of publications could contain errata published in 2023 for otherwise older publications. Please remove any publications for which the `year` field is older than 2023. In addition, check if there are any publications with more than one DOI string. These are typically the already-mentioned errata publications but it is nevertheless good to double-check the reason for more than one DOI string. A convenient way to get a quick overview of this type of information is to run the following two commands

```
cat list_of_papers_${L_YEAR}-${C_YEAR}.bib | grep -i year | grep -v ${L_YEAR} | grep -v ${C_YEAR}
cat list_of_papers_${L_YEAR}-${C_YEAR}.bib | grep -i doi
```

Either way, you will need to decide how to handle such publications, exclude them altogether or keep them but with just one DOI string (we generally do not upload errata publications).

3. Export from [CroRIS](https://www.croris.hr/) the list of all publications from the same author. Currently CroRIS can export only into a Microsoft Word file (note that the export feature is available only to logged in users). Name this file `CroRIS_export_${DATE}.docx`, convert it into a plain text file and extract a list of DOIs from it as in the following example

```
libreoffice --headless --convert-to txt CroRIS_export_${DATE}.docx

cat CroRIS_export_${DATE}.txt | grep "doi: " | awk -F 'doi: ' '/1/ {print $2}' > CroRIS_DOIs_${DATE}.txt
```

This list of DOIs is used for exclusion in the next step to prevent creation of duplicate entries.

4. Check that the content of [`configuration.py`](https://gitlab.cern.ch/CMS-IRB/CroRIS/blob/master/configuration.py) is correctly defined. Next, run the following command

```
python -u prepare_input.py -c cms -i list_of_papers_${L_YEAR}-${C_YEAR}.bib -o CroRIS_input_${C_YEAR}.json -e CroRIS_DOIs_${DATE}.txt |& tee prepare_input_${L_YEAR}-${C_YEAR}_`date "+%Y%m%d_%H%M%S"`.log
```

where the `-c` argument should be set as appropriate. For more information about the available command-line options, run

```
python prepare_input.py -h
```

**NOTE:** Piping the script output to the `tee` command will print it to the screen and save it in a log file containing a time stamp in its name.

In the above example `prepare_input.py` takes `list_of_papers_${L_YEAR}-${C_YEAR}.bib` as input, collects all the needed information and stores it in the `CroRIS_input_${C_YEAR}.json` file.

The format of the output JSON file conforms to the specifications of the [CROSBI API](https://wiki.srce.hr/display/CRORIS/CROSBI+API) of the CroRIS database.

## Importing publications to CroRIS

Send the output JSON file `CroRIS_input_${C_YEAR}.json` to croris-app@srce.hr and system admins will take care of the import. In case the JSON would contain any publications that are already in the CroRIS database, those publications will be skipped during the import based on their DOI identifiers.

## Advanced options

### Linking publications with projects

To link project(s) to a specific publication, an additional `projects` field containing a comma-separated list of project CroRIS IDs needs to be added to that publication's entry in the input BibTeX file as shown in the following example

```
@article{CMS:2022suh,
    author = "Tumasyan, Armen and others",
    collaboration = "CMS",
    title = "{Search for a massive scalar resonance decaying to a light scalar and a Higgs boson in the four b quarks final state with boosted topology}",
    eprint = "2204.12413",
    archivePrefix = "arXiv",
    primaryClass = "hep-ex",
    reportNumber = "CMS-B2G-21-003, CERN-EP-2022-034",
    doi = "10.1016/j.physletb.2022.137392",
    journal = "Phys. Lett. B",
    volume = "842",
    pages = "137392",
    projects = "3419",
    year = "2023"
}
```

### Known problems

Some publications are missing the `number_of_pages` field in their metadata. A workaround for such cases is to add by hand the `totpages` field in the input BibTeX file and set its value to the actual number of pages of the published document.

## Contact information

E-mail: Dinko.Ferencek@irb.hr
