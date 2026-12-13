# Family Tree Project — High-Level Plan

## 1. Project summary

Build a server-rendered family-tree application using only **HTML, CSS, Java, DSA, SQL, and MySQL**. A user selects a member profile; the page reloads with that member highlighted at the center of the tree. The user can choose between:

1. **Immediate Family** — show only the selected member, their recorded parents, and their recorded children.
2. **Entire Tree** — show every stored member and every recorded parent-child relationship.

The selected member remains the focus in either mode. Selecting a different profile recenters the view on that person. The application uses regular HTML links/forms and Java server-side rendering, so no client-side JavaScript is needed.

Here, "center" means the selected profile is the visual anchor in its generation row (and the main focus of the selected component in Entire Tree mode). Selection is navigation only; it does not authenticate the visitor or prove that they are the named family member.

## 2. Project objectives

- Present members as selectable profile cards in a clear family-tree layout.
- Keep the selected member visually centered and clearly highlighted.
- Let users switch modes without losing the selected member.
- Hide siblings, spouses, cousins, and other relatives from Immediate Family mode unless they are also the selected member's recorded parent or child.
- Show all records in Entire Tree mode, including separate disconnected family groups without inventing connections between them.
- Use DSA in Java to traverse and arrange family relationships reliably.
- Protect family information and handle incomplete or invalid records clearly.

## 3. User experience

### Initial page

- Show a tree overview and instructions to select a profile.
- Optionally configure a default selected member for the first visit.
- Each profile card is a normal HTML link.

### Selected member

- Visually emphasize the selected member in the center of their generation/view.
- Display their name and optional agreed profile details.
- Selecting another profile reloads the page with that person selected.
- The selected profile is addressable by a stable HTML fragment so a page reload can bring it into view without JavaScript.

### View selection

Provide two clear controls:

- **Immediate Family:** selected member + recorded parents + recorded children only.
- **Entire Tree:** every stored member and recorded parent-child link.

Keep the selected member ID when switching modes. In Entire Tree mode, disconnected groups remain visually separate and have no artificial relationship lines.

## 4. Scope

### First release

- Read-only browsing of seeded or otherwise preloaded MySQL family data.
- Member selection, centered/highlighted display, and two view modes.
- Server-rendered HTML with CSS tree layout.
- Java HTTP request handling, JDBC access, relationship logic, and DSA.
- Empty states for missing parents/children, invalid-member handling, and disconnected-group rendering.
- Responsive layout, keyboard access, prepared SQL statements, and safe HTML escaping.

### Out of scope

- JavaScript, SPA frameworks, third-party graph/layout libraries, and other application stacks.
- Website-based editing in the first release.
- Accounts, messaging, photos, and social functionality.
- Guessing relationships from names, dates, or shared data.
- Public use of real family data before privacy/access decisions are made.
- Authentication or authorization based only on selecting a profile.

## 5. Technology and architecture

| Area | Technology | Role |
|---|---|---|
| Page structure | HTML | Profile cards, tree groups, links, mode controls |
| Styling | CSS | Generations, selected profile, connectors, responsive layout |
| Server-side application | Java | HTTP handling, validation, relationship services, HTML rendering |
| Data structures and algorithms | Java DSA | Graph representation, traversal, cycle checks, generation assignment |
| Database | MySQL | Stores members and parent-child links |
| Database language/access | SQL with Java JDBC | Schema, queries, transactions, prepared statements |

Use the JDK's built-in `com.sun.net.httpserver.HttpServer` for HTTP handling, and standard JDBC for database access. MySQL Connector/J is the required JDBC driver between Java and MySQL; it is a database connector, not an additional application framework. Do not add Servlet/JSP frameworks, JavaScript, or a graph library.

## 6. High-level data design

- **Member:** stable ID, first name, last name, optional birth/death dates.
- **ParentChild:** directional link from `parent_id` to `child_id`.
- Derive parent and child lists from ParentChild records; do not duplicate them as separate stored lists.
- Use MySQL foreign keys and a composite key to protect relationship integrity.
- For the initial rules, a member can have zero, one, or two recorded parents.
- Do not infer spouses or other relationship categories.

## 7. DSA approach

- Represent the family data as a directed graph using Java adjacency lists and `Map`, `List`, `Set`, and `Deque`.
- Use breadth-first or depth-first traversal to find related members and connected components.
- Assign generation levels relative to the selected member and order cards deterministically.
- Use a topological-sort/cycle check to detect invalid parent-child cycles.
- Target `O(V + E)` graph construction/traversal and `O(V log V)` worst-case sorting, where `V` is the number of members and `E` is the number of parent-child links.
- Implement these algorithms with Java collections, not a third-party DSA library.

## 8. Delivery plan

### Phase 1 — Setup and scope

- Set up a JDK, MySQL 8.x, and MySQL Connector/J.
- Decide the default selected profile and whether authentication is needed before real data is used.
- Keep JDBC credentials outside source code.

**Deliverable:** runnable Java/HTTP skeleton and confirmed application behavior.

### Phase 2 — Schema and sample data

- Create the MySQL `member` and `parent_child` tables, indexes, and constraints.
- Load fictional sample records covering multiple generations, missing parent/child records, and disconnected groups.
- Verify queries and graph input.

**Deliverable:** reproducible schema and sample dataset.

### Phase 3 — Java, JDBC, and DSA

- Implement member/relationship DAOs and prepared queries.
- Build adjacency maps, graph traversal, component discovery, cycle validation, and generation layout.
- Build view models for Immediate Family and Entire Tree.

**Deliverable:** correct data and layout models for both modes.

### Phase 4 — HTML and CSS

- Render profile cards, selected-member focus, and mode controls.
- Add CSS generation rows, relationship connectors, focus states, and narrow-screen layout.
- Ensure HTML works without JavaScript.

**Deliverable:** usable server-rendered family tree.

### Phase 5 — Verification and release readiness

- Test both modes, data-integrity cases, rendering, keyboard navigation, and privacy handling.
- Document how to start MySQL and the Java server.
- Keep real family data restricted until access requirements are addressed.

**Deliverable:** tested MVP and run instructions.

## 9. Success criteria

1. The application uses only HTML, CSS, Java, DSA, SQL, and MySQL (with the JDBC driver required for Java-to-MySQL connectivity).
2. Selecting a profile centers/highlights that member.
3. Immediate Family displays exactly the selected member, their recorded parents, and their recorded children.
4. Entire Tree displays all stored members and links; disconnected groups remain separate.
5. Switching modes retains the selected member, and selecting another member retains the current mode.
6. Missing data, invalid IDs, and data-integrity errors are handled safely.
7. Java DSA traversal terminates, avoids duplicate profile cards, and preserves recorded links.

## 10. Companion document

See [FAMILY_TREE_LOW_LEVEL_PLAN.md](./FAMILY_TREE_LOW_LEVEL_PLAN.md) for the detailed requirements, project structure, MySQL schema/queries, Java DSA algorithms, layouts, and tests.