# Check Pagination for Missing and Repeated Records

*Engineering · GoviStudio knowledge library*

A paginated response can look correct one page at a time while silently omitting records. Test the complete traversal with a controlled dataset.

## Seed a known set
Create records with stable identifiers and predictable ordering. Choose a page size that produces multiple pages and a final partial page.

## Traverse and compare
Collect identifiers across pages. Compare them with the expected set and flag duplicates. Check how the API signals the end of the list.

## Consider changing data
If the API supports changes during traversal, test the documented behavior when a record is inserted or removed. Cursor and offset pagination can behave differently, so verify the promised semantics.

## Worked example

Seed eleven records and request pages of four. The expected pages contain four, four and three unique identifiers. Combine the results and compare the set with the seed. A repeated identifier indicates a traversal or ordering problem.

---

For more on the publisher’s software work, visit [GoviStudio](https://www.govistudio.com/).

*This article was prepared with AI assistance. Examples are illustrative.*
