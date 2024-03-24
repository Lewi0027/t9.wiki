# Objective

Create a webpage for a fictitious company that includes an activity that creates a "color coordinate" sheet.


---

## General Requirements

> [!NOTE]
> **Progressive Work**: The expectation is that you work on the assignment as you learn those topics and do a little bit of work each week.

> [!IMPORTANT]
> - [ ] A name and logo
> - [ ] A homepage 
>   <details><summary>More info</summary> 
>   
>   - [ ] Modern design 
>   - [ ] Basic welcome information 
>   - [ ] Useful links to other pages 
>   
>   </details>
> 
> - [ ] An about page
>   <details><summary>More info</summary> 
>   
>   - [ ] Team member names 
>   - [ ] Team member biographies 
>   - [ ] Picture or graphic avatar for each team member 
>   
>   </details>
> 
> - [ ] A Color Coordinate Generation page 
>   <details><summary>More info</summary> 
>   
>   - [ ] Upper table 
>   - [ ] Lower table 
>   - [ ] Print view
>   
>   </details>

---

## Accessibility Requirements

> [!IMPORTANT]
>
> **Requirements**: 
> - [ ] *Colors*: Need to have at least 3 unique colors displayed (not including black or white).
> - [ ] *Contrast*: Colors chosen for displaying text or acting as a separator between two elements have a contrast value of AT LEAST 7.

> [!NOTE]
>
> **Color contrastor checker**: [WebAIM: Contrast Checker](https://webaim.org/resources/contrastchecker/)

---
## Home page

> [!NOTE]
>
> **Design**: Looks sleek, no white on black unless it is on hover, dropdown, or a text field. Don't use entire width, but use most of it.

> [!IMPORTANT]
>
> - [ ] Company Name 
> - [ ] Company Logo
>     - [ ] Looks good in greyscale


---

## Color Coordinate Generation

> [!IMPORTANT]
>
> - [ ] **Dynamic**: Page behaves differently if it receives URL parameters.
> 
> **Validation**:
> * - [ ] *Rows and Columns*: Value must be between 1 and 26. `Value = numberOfRCs`
> * - [ ] *Number of colors*: Value must be between 1 and 10. `Value = numberOfColors`

> [!WARNING]
>
> - [ ] Validation must include meaningful error messages for invalid values.

> [!IMPORTANT]
>
> **Product**: Generates two tables.
> - [ ] *Upper Table*
>   <details><summary>More info</summary> 
>    
>   - [ ] Size: 2 columns by `numberOfColors` rows 
>   - [ ] Table spans most of the width of the page
>   - [ ] Left column: 20% table width; Right column: 80% table width
>   - [ ] No header row on this table
>   - [ ] Each of the left column cells has a drop-down with 10 color names<br>
>     - Red<br>
>     - Orange<br>
>     - Yellow<br>
>     - Green<br>
>     - Blue<br>
>     - Purple<br>
>     - Gray<br>
>     - Brown<br>
>     - Black<br>
>     - Teal<br>
>   - [ ] Color drop-downs cannot select same color<br>
>   - [ ] Color drop-down ordered in an intuitive manner
>
> - [ ] *Lower Table*
>   <details><summary>More info</summary> 
>   
>   - [ ] Size: (`numberOfRCs`+ 1) * (`numberOfRCs`+ 1)
>   - [ ] Table is always square
>   - [ ] Individual cells are always square
>   - [ ] Upper-leftmost cell is empty
>   - [ ] Top is numbered A-Z starting after empty cell
>   - [ ] Side is numbered 1-26 starting after empty cell

> [!WARNING]
>
> - [ ] Upper table informs user in a non-intrusive manner if they try and select the same color for both columns (not an alert).

---

## Printable View

> [!IMPORTANT]
>
> - [ ] Button at bottom of page for printable view
> - [ ] Opens **separate page** for user (not a print menu)
> - [ ] Retains selected dimensions/values
> - [ ] Should print on one page of 8.5" x 11" paper in portrait mode
>    - [ ] Split to two pages if too large. One table on each.
> - [ ] Should render in greyscale
>    - [ ] Include a greyscale logo and company name as a header
> - [ ] Selected color names will appear in drop-down cells, plain text.

---

## Submission

> [!IMPORTANT]
> Each member of the team must have a hosted version of the project!<br>

> [!NOTE]
> Suggested path: https://cs.colostate.edu:4444/~eid/GroupName/index.php

---

## Grading Breakdown

- [ ] Turning in the assignment [10]
- [ ] Website has a color scheme of at least 3 unique colors not including Black and White. [10]
- [ ] Colors Displayed over each other as text or to create separation have a WebAIM contrast level of 7 or higher [10]
- [ ] Member Biographies [10]
- [ ] Color Coordination page has input form [10]
- [ ] Parameter Validation [10]
- [ ] Tables generated as specified [10]
- [ ] Color selector obeys selection restrictions (no duplicate colors and rollback to original choice) [10]
- [ ] Print View [10]
- [ ] Site available on team member's local_html at the specified URL [10]

> [!NOTE]
> **Extra credit**: Submission of team post-survey [10] <br>
>   - Survey will be available for a few days starting at the due date of this assignment