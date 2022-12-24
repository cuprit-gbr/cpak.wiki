# Run cPAK on Windows.

## First install Python3 via Windows apps center:

![2022-12-24 12 00 56 PM](https://user-images.githubusercontent.com/20478652/209433367-de052373-4684-428f-95a0-87e94591daf7.jpeg)

## Search for Python and install the latest Version

![2022-12-24 11 52 41 AM](https://user-images.githubusercontent.com/20478652/209433393-526bf2c3-8119-4859-ab96-ee706a81a0bd.jpeg)

## Download the latest release from the release page:
https://github.com/cuprit-gbr/cpak/releases
(right click on the name cpak. [not the zip or tar.gz])

![Bildschirmfoto 2022-12-24 um 11 45 38](https://user-images.githubusercontent.com/20478652/209433464-f69dbfc5-7804-44a3-8483-e6d5d1d422ba.png)

## Save it to documents

![2022-12-24 11 46 51 AM](https://user-images.githubusercontent.com/20478652/209433489-92b4b0c0-18b8-4242-96bf-08ae625aedca.jpeg)

## Open the command prompt:
 
![2022-12-24 12 20 02 PM](https://user-images.githubusercontent.com/20478652/209433533-ecb45ffd-534f-42a3-9503-d3b57b681359.jpeg)

## Install a needed package on windows:

`pip3 install colorama`


![2022-12-24 12 05 31 PM](https://user-images.githubusercontent.com/20478652/209433553-824f03a1-c00d-43e2-89ee-9a83b73b6d59.jpeg)

## Create / set your settings. You get the API Key from repo.dainst.org admin backend:

You can see required files by use of `--help`

`cpak set-settings --help`
`Usage: python -m cpak set-settings [OPTIONS]`

  `Create file 'settings.ini'`

`Options:`
  `--api-key TEXT    your iDAI.open_data API Key  [required]`
  `--url URL         your iDAI.open_data url  [required]`
  `--owner-org TEXT  The owner organisation. (default: dai-external)`
  `--username TEXT   Your Username, will be written to package-upload-log.json`
                    `[required]`
  `--overwrite`
  `--help            Show this message and exit.`

![2022-12-24 12 12 58 PM](https://user-images.githubusercontent.com/20478652/209433583-88e8608e-a34a-486e-bdce-44d67f09a2b2.jpeg)

## Check your settings
![2022-12-24 12 14 43 PM](https://user-images.githubusercontent.com/20478652/209433596-e6e16cda-232b-4014-a5bc-5329bb4dfe2a.jpeg)


