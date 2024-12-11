## Goals of the `econid` package

1. **Reduce dependency upon and burden upon the World Bank API.** Currently, to get the list of geographies or counterparts from the World Bank requires an API call. If we add `econid` as a package dependency, we can provide the geographies and counterparts as a static data object and just make sure we run a regular workflow to update it. That way we can eliminate some API calls for the user.

2. **Standardize country names.** Provide a standardization function that takes a character vector of country names and transforms them into data viz-friendly standardized names. If it doesn't match, preserve whatever value is already in the column.

3. **Export a table with standardized economy name, economy id, economy type.** Use these as the first three columns when people list geographies in `wbids`. Replace the names column from the API, but provide something like `verbose=TRUE` that allows users to include the original unaltered values from the API.

4. **Enable mapping of countries to counterparts.** World Bank uses one set of ids (alphabetic string) for the geographies, and another (numeric string) for the counterparts. We want to maybe drop the numeric counterpart ids, inserting a column with country ids that can be used for joins, which will be NA for non-countries. (There are a number of counterparts that don't have corresponding geographies, so we will leave these as numeric strings.) Preferably, we should do this...

    a. without reference to the `countrycodes` package (and other GPL-3.0 dependencies, preferably with a test to verify that no such dependencies are used);
    b. in a way that allows repeatable automation to update the mappings as World Bank changes them;
    c. in a centralized microservice package (i.e., `econid`) that can be used by other packages in the tidy econ dataverse.

5. **Augment the World Bank data with additional aggregates.** If we know, for example, country membership in the Paris Club, we can create a synthetic aggregate that sums across Paris Club members. So we want to create a function that returns a mapping of the World Bank geographies to the additional aggregates. (`countrycode/dictionary/get_world_bank.R` has a URL for a World Bank file with their standard aggregate groupings. He also has `get_un.R`. The))

6. **Map World Bank geographies to equivalent geographies in other datasets.** Ideally, we want to be able to easily join World Bank geography ids to the ids in other datasets, especially from the IMF. As above, we want to avoid GPL-3.0 dependencies, manual hardcoded mappings, and duplicated code across packages. An important consideration here is that geography definitions might differ between the World Bank and other datasets, and it would be nice to have a way to detect and handle this.

7. **Provide a standardized set of geography codes?** Honestly I think there are open questions about this goal. Are we creating our own standard? What's the point of such a standard (i.e., how and where is it used)? Currently, we're mixing alphabetic and numeric codes in the same counterparts column, which is ugly, so I think there's a case to be made for a new standard that provides unique, interpretable alphabetic codes for all geographies, including countries and aggregates. But it could be a lot of work to create and maintain, especially given differences in geography definitions between the World Bank and other datasets, so we should be cautious about committing to this. The primary goal of our work, I think, is to enable simple interoperability between datasets, not to be a standard-setter (though there's money in that, if the rates charged by ISO for API access are any indication).

## Status of the `econid` package

An MVP of the `econid` package would need to: 1. accomplish at least one of the goals above, and 2. be available on CRAN.

### Progress toward goals

- [ ] Complete one of the goals above.
- [ ] Submit to CRAN.

Goal 1

- [x] Scrape and export the World Bank geographies and counterparts.
- [ ] Automate the process, detecting changes and updating/alerting as needed.
- [ ] Export these as static data objects.
- [ ] Write tests and documentation.

Goal 2

- [ ] Develop regex to allow for matching on country names.
- [ ] Automate the process to generate this mapping, detecting changes and updating/alerting as needed.
- [ ] Export this mapping as a static data object (and/or a helper function).
- [ ] Write tests, including to check that we don't have any GPL-3.0 dependencies, and documentation.

Goal 3

- [ ] Scrape Paris Club membership.
- [ ] Automate the process, detecting changes and updating/alerting as needed.
- [ ] Export this mapping as a static data object (and/or a helper function).
- [ ] Write tests and documentation.

Goal 4

- [ ] Scrape and export IMF country codes.
- [ ] Map IMF country codes to World Bank country/counterpart codes.
- [ ] Export these mappings as static data objects (and/or helper functions).
- [ ] Write tests and documentation.

Goal 5

- [ ] Develop a standardized set of geography codes that encompasses all of the geographies in the World Bank, IMF, and other datasets.
- [ ] Export these codes as a static data object (and/or helper function).
- [ ] Write tests and documentation.
