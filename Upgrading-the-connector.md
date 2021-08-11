## Versioning
We use the MAJOR.MINOR semantic: MAJOR versions contain incompatible API or configuration changes, and MINOR versions contain new functionality added in a backwards-compatible manner.

## Upgrading
To upgrade the connector, the preferred process is to:
1. Stop the connector.
2. Create a security copy of the current state of your connector.
2. Read the Release notes and follow the specific upgrade guide for the new version (if one is provided).
3. Pull the release into your repository.
4. Build and restart the connector.
5. Test the connector, if you find any issue, please [create an issue](https://github.com/paypal/mirakl-hyperwallet-connector/issues) on the repository and restore your security copy of your connector.

When the upgrading process requires any manual steps different from just picking up the new version from the repository, a new Upgrading to X.X Version page will be created on our Wiki, and should be followed while making the upgrade. For example, for version 3.2, refer to [_Upgrading to 3.2 Version_ page](https://github.com/paypal/mirakl-hyperwallet-connector/wiki/Upgrading--to-3.2-Version) page and go through all the defined steps.

## Reporting an issue
* Search Existing issues & pull requests, both open and closed. Determine whether or not a bug report has been dispatched. What is the status of the report? Are there any other bugs to be looked at? If so issue another bug report.
* When reporting problems involving a server, include the same information for the server side. 
* Describe your issue properly, write a complete and pleasantly informative bug report.

For further inspiration, read reports that were resolved successfully, http://www.chiark.greenend.org.uk/~sgtatham/bugs.html, http://stackoverflow.com/questions/how-to-ask and http://whathaveyoutried.com/.