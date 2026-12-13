# Family Tree Project — Low-Level Plan

This document defines the implementation details for [FAMILY_TREE_HIGH_LEVEL_PLAN.md](./FAMILY_TREE_HIGH_LEVEL_PLAN.md). It uses only HTML, CSS, Java, DSA implemented in Java, SQL, and MySQL. The MySQL Connector/J driver is required for JDBC connectivity; no web framework, JSP/Servlet stack, JavaScript, or graph library is planned.

## 1. Functional requirements

### FR-1: Initial view

- `GET /tree` displays the overview or a configured default member.
- Each member is a selectable HTML profile card.
- If no member is selected, show instructions or choose the configured starting profile.

### FR-2: Selected member

- Center and visually emphasize the selected member in the rendered tree.
- A selected member is identified by a valid `memberId`.
- Unknown IDs return a not-found page; malformed IDs return a clear invalid-request response.
- "Centered" means the selected card is placed in the middle of its generation row; in Entire Tree mode, its connected component is the primary focus and is rendered before other components. The page links to the selected card's HTML fragment so the browser brings it into view after navigation without JavaScript.
- Selecting a profile changes the browsing focus only. It is not authentication or authorization.

### FR-3: Immediate Family mode

- Display exactly the selected member, their recorded parents, and their recorded children.
- Do not show siblings, spouses, cousins, or unrelated members in this mode.
- Show independent empty-state messages if no parent or no child records exist.
- Do not create placeholder profiles or infer missing relationships.

### FR-4: Entire Tree mode

- Display every row in `member` and every recorded link in `parent_child`.
- Highlight the selected member and use that member as the layout anchor for their connected component.
- Render disconnected components separately, with no fabricated links.
- Retain every explicit relationship even when a family graph cannot be shown as a simple single-parent tree.

### FR-5: Mode switching and navigation

- Provide labeled **Immediate Family** and **Entire Tree** controls.
- Mode changes retain the selected `memberId`.
- Profile links retain the active mode and center the newly selected member.
- Use standard HTTP links/forms; no JavaScript is required.

## 2. Technical constraints and quality requirements

- Front end: HTML and CSS only.
- Application logic and DSA: Java and standard Java collections only.
- Persistence: MySQL using SQL and JDBC.
- Use the JDK's built-in `com.sun.net.httpserver.HttpServer` for HTTP handling.
- Use MySQL Connector/J only as the JDBC driver needed for MySQL connectivity.
- Do not add a Servlet/JSP framework, JavaScript, third-party graph library, or CSS framework.
- Use `PreparedStatement` for request-dependent SQL.
- Escape profile data before placing it in HTML.
- Keep database credentials out of source control and user-facing errors.
- Use fictional data for development and testing.

## 3. Suggested source layout

```text
src/
  main/
    java/
      familytree/
        Main.java
        web/
          FamilyTreeHttpServer.java
          TreeHandler.java
          StaticFileHandler.java
          HtmlRenderer.java
        service/
          FamilyTreeService.java
          TreeGraphService.java
          TreeLayoutService.java
        dao/
          MemberDAO.java
          RelationshipDAO.java
          DatabaseConnection.java
        model/
          Member.java
          ParentChildLink.java
          TreeViewModel.java
          TreeNodeView.java
    resources/
      public/
        index.html
        family-tree.css
```

Keep the exact package names flexible. The Java server serves static HTML/CSS and generates the member-card/tree content from a Java view model. The first release is read-only; sample information can be inserted using MySQL SQL scripts. Compile with the JDK and provide the MySQL Connector/J JAR on the runtime classpath.

### Component responsibilities

- **`Main` / `FamilyTreeHttpServer`:** read configuration, open MySQL connectivity, start the JDK HTTP server, and register routes.
- **`TreeHandler`:** parse `memberId` and `view`, call the service, choose the HTTP status, and send the generated response.
- **`StaticFileHandler`:** serve the static HTML entry point and CSS file.
- **`HtmlRenderer`:** produce escaped HTML for tree cards, mode controls, errors, and empty states.
- **`MemberDAO`:** load member rows with JDBC.
- **`RelationshipDAO`:** load parent-child rows and the selected member's parents/children.
- **`FamilyTreeService`:** apply view-mode rules and build the exact data set to display.
- **`TreeGraphService`:** create adjacency structures, traverse components, assign generations, and detect invalid directed cycles.
- **`TreeLayoutService`:** sort and group cards, keeping the selected profile central.
- **Model classes:** carry member, relationship, view-mode, generation, and error/empty-state data to the renderer.

## 4. HTTP route and request flow

### Routes

| Request | Expected result |
|---|---|
| `GET /tree` | Show overview or configured starting profile |
| `GET /tree?memberId=42&view=immediate` | Center member 42; show only that member, their parents, and children |
| `GET /tree?memberId=42&view=all` | Center member 42; show every member and recorded link |
| `GET /family-tree.css` | Serve CSS |

Use the actual server base path when constructing links. Accept only `view=immediate` or `view=all`. Document the default view. Member-card links include both the new selected ID and active view, plus a fragment for the selected card (for example `#member-42`); mode links include the current member ID and its fragment.

### Request flow

1. Parse the URL query parameters and validate the member ID and mode.
2. Load the selected member from MySQL; return 404 if absent.
3. For Immediate Family, load only the selected member, parent rows, and child rows.
4. For Entire Tree, load every member and parent-child link.
5. Build the view model and use Java DSA for grouping/layout as required.
6. Render escaped HTML and send the correct content type/status.
7. Clicking a profile or mode control submits a normal GET request and renders the new state.

Give each member card a stable ID such as `member-42`. Set a suitable CSS `scroll-margin-block` on cards so fragment navigation leaves the selected card comfortably in view. Do not rely on JavaScript for focus, navigation, or mode switching.

Set a finite request-body/URL policy if forms are added later. For these read-only links, do not accept data-changing requests.

## 5. MySQL schema

Use MySQL 8.x with InnoDB. MySQL 8.0.16 or later enforces `CHECK` constraints.

### `member`

| Column | Type | Rule |
|---|---|---|
| `member_id` | `INT` | Primary key, auto-increment |
| `first_name` | `VARCHAR(100)` | Required |
| `last_name` | `VARCHAR(100)` | Required |
| `birth_date` | `DATE` | Nullable |
| `death_date` | `DATE` | Nullable |

Avoid adding sensitive or unnecessary profile attributes.

### `parent_child`

| Column | Type | Rule |
|---|---|---|
| `parent_id` | `INT` | Foreign key to `member.member_id` |
| `child_id` | `INT` | Foreign key to `member.member_id` |

Suggested DDL:

```sql
CREATE TABLE member (
    member_id INT NOT NULL AUTO_INCREMENT,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    birth_date DATE NULL,
    death_date DATE NULL,
    PRIMARY KEY (member_id)
) ENGINE = InnoDB;

CREATE TABLE parent_child (
    parent_id INT NOT NULL,
    child_id INT NOT NULL,
    PRIMARY KEY (parent_id, child_id),
    INDEX idx_parent_child_child_id (child_id),
    CONSTRAINT fk_parent_child_parent
        FOREIGN KEY (parent_id) REFERENCES member (member_id)
        ON DELETE RESTRICT,
    CONSTRAINT fk_parent_child_child
        FOREIGN KEY (child_id) REFERENCES member (member_id)
        ON DELETE RESTRICT,
    CONSTRAINT chk_parent_child_not_self
        CHECK (parent_id <> child_id)
) ENGINE = InnoDB;
```

The composite key prevents duplicate parent-child links. The primary key indexes `parent_id`; the explicit `child_id` index supports parent lookups. The first version permits zero, one, or two recorded parents per child; if write operations are added, enforce the two-parent limit and cycle validation in Java inside a transaction.

### SQL query intent

Bind all placeholders using JDBC `PreparedStatement`; never concatenate a request value into SQL.

**Selected member**

```sql
SELECT member_id, first_name, last_name, birth_date, death_date
FROM member
WHERE member_id = ?;
```

**Parents of selected member**

```sql
SELECT p.member_id, p.first_name, p.last_name, p.birth_date, p.death_date
FROM member p
JOIN parent_child pc ON pc.parent_id = p.member_id
WHERE pc.child_id = ?
ORDER BY p.last_name, p.first_name, p.member_id;
```

**Children of selected member**

```sql
SELECT c.member_id, c.first_name, c.last_name, c.birth_date, c.death_date
FROM member c
JOIN parent_child pc ON pc.child_id = c.member_id
WHERE pc.parent_id = ?
ORDER BY c.last_name, c.first_name, c.member_id;
```

**All members and links for Entire Tree**

```sql
SELECT member_id, first_name, last_name, birth_date, death_date
FROM member
ORDER BY last_name, first_name, member_id;

SELECT parent_id, child_id
FROM parent_child
ORDER BY parent_id, child_id;
```

For a small first version, load all member/link rows for Entire Tree in two queries and build the graph in Java. If data grows, optimize query and rendering performance without silently hiding stored members from this mode.

## 6. Java DSA and graph design

Let `V` be the number of member records and `E` the number of parent-child links.

### Data structures

| Purpose | Java structure |
|---|---|
| Members by ID | `Map<Integer, Member>` implemented with `HashMap` |
| Parent IDs by child ID | `Map<Integer, List<Integer>>` |
| Child IDs by parent ID | `Map<Integer, List<Integer>>` |
| Already visited members | `Set<Integer>` implemented with `HashSet` |
| BFS work queue | `Deque<Integer>` implemented with `ArrayDeque` |
| Generation per member | `Map<Integer, Integer>` |
| Generation row output | `Map<Integer, List<TreeNodeView>>` |

### Algorithms

1. **Build adjacency lists:** load the member and relationship rows into maps/lists. Time and space: `O(V + E)`.
2. **Build Immediate Family:** add the selected member, parents, and children to an ID-keyed set. This avoids duplicate cards. Assembly is `O(P + C)` after the SQL lookups, where `P` and `C` are the selected member's parent/child counts.
3. **Find connected components:** for Entire Tree, run BFS (or DFS with an explicit stack) over parent and child edges. Use a visited set so each vertex/edge is processed a bounded number of times. Time: `O(V + E)`.
4. **Assign generations around the selection:** set the selected member to generation `0`. Moving to a parent subtracts one; moving to a child adds one. BFS assigns a deterministic first generation. If a valid graph offers another path to a member at a different generation, keep one deterministic placement, record the conflict, and preserve the alternate edge in the output.
5. **Detect directed parentage cycles:** run Kahn's topological-sort algorithm over parent-to-child edges. If fewer than `V` vertices are removed from the queue, a directed cycle exists. Time: `O(V + E)`. Run this check on seeded data; require it before future relationship writes.
6. **Center and order profiles:** sort members by generation, then by last name, first name, and ID for stable output. In the selected member's generation, divide the other cards into balanced left/right lists and insert the selected card between them. Worst-case sorting: `O(V log V)`.

Do not treat the family as a simple binary tree: a child may have two parents and a member may have multiple links. Render each member once and retain every recorded edge, even if a CSS connector cannot show every edge cleanly.

## 7. View-model and layout rules

### Immediate Family

The view model includes exactly:

1. The selected member.
2. The selected member's recorded parents.
3. The selected member's recorded children.

Deduplicate by `member_id`. Exclude siblings, spouses, and all other members. Render the selected member as the center anchor, parent cards above, and child cards below:

```text
          [Parent] [Parent]
             [SELECTED]
       [Child] [Child] [Child]
```

Show separate messages for no recorded parents and no recorded children. Do not invent unknown relative profiles.

### Entire Tree

- Include all rows from `member` and all links from `parent_child`.
- Build and render every connected component separately.
- In the selected member's component, use their generation as zero and visually center/highlight them.
- For other components, determine a root or a deterministic generation anchor and keep the component separate.
- If relationship paths imply conflicting generation placement, render one card, retain all links, and use the generation conflict rule above.
- Stop traversal on visited IDs. A directed cycle is a data-integrity problem, not a reason to loop indefinitely.

### HTML and CSS

- Use semantic headings and containers for each component and generation row.
- Use HTML anchors for profile selection and a GET form or links for mode changes.
- Give each member card a stable fragment ID and include that fragment in profile-selection links.
- Use CSS Grid/Flexbox for generation rows and responsive wrapping.
- Emphasize the selected profile with a border/label/focus style, not color alone.
- CSS connectors are decorative; relationships and navigation must remain understandable without them.
- Use visible keyboard focus and avoid requiring hover to reveal profile information.

## 8. Error handling, data integrity, and privacy

- Invalid `memberId`: return a clear 400-style page or validation response.
- Unknown member: return 404 with a link back to the tree.
- MySQL unavailable/query failure: log diagnostic details server-side and return a generic error page.
- HTML-escape member names and other displayed fields.
- Keep JDBC URL/user/password outside source code.
- Use synthetic family data in development.
- Do not deploy real family records publicly until access-control and authentication requirements are decided.
- For future editing: reject self-parent links, duplicate links, more than two parents, and cycles; use a transaction.

## 9. Implementation phases

1. **Set up JDK and MySQL:** install MySQL 8.x/JDK, configure the MySQL Connector/J driver and private connection settings.
2. **Create schema and seed data:** tables, keys, indexes, and fictional multi-generation examples.
3. **Implement JDBC access:** member lookup, parent query, child query, all-member query, and all-link query.
4. **Implement graph DSA:** adjacency lists, traversal, components, cycle detection, generation assignment, and selected-card positioning.
5. **Implement HTTP/rendering:** Java built-in HTTP server, route parsing, view modes, escaped HTML, error states.
6. **Implement CSS:** profile cards, selected-state styling, generation rows, connectors, and mobile/keyboard behavior.
7. **Verify:** run the functional, algorithm, data-integrity, output-escaping, and privacy tests below.

## 10. Test plan

### Functional cases

- Initial page displays member profiles or the configured default member.
- Clicking a profile centers/highlights that member.
- Immediate Family contains exactly the selected member, their parents, and their children.
- Immediate Family hides siblings, spouses, cousins, and unrelated profiles.
- Missing parent/child data displays the correct empty messages.
- Entire Tree includes every stored member and every recorded relationship.
- Disconnected components remain separate and do not receive artificial links.
- Switching modes retains the selected member.
- Selecting another profile retains the mode and recenters on the new member.
- Unknown and malformed IDs produce appropriate error responses.

### DSA and data-integrity cases

- Adjacency maps contain every database edge in the correct direction.
- BFS/DFS handles repeated paths without duplicate cards or infinite loops.
- Connected-component discovery includes all connected members exactly once.
- Directed cycle detection reports a cyclic parentage graph.
- Generation assignment is stable for the same graph and records conflicts without dropping edges.
- Duplicate parent-child links and self-parent links are rejected by constraints.
- If editing is introduced, third-parent and cycle attempts are rejected.

### Rendering and safety cases

- Names containing `<`, `>`, `&`, quotes, or apostrophes render as text.
- All request-dependent SQL uses prepared statements.
- Database errors do not reveal credentials, SQL text, or stack traces to users.
- Keyboard navigation, focus visibility, contrast, and narrow-screen layout are checked.

## 11. Definition of done

- Both view modes work and retain the selected member.
- Immediate Family displays only the selected member, parents, and children.
- Entire Tree displays all stored members and links, with disconnected components separate.
- Java DSA traversals terminate, do not duplicate nodes, and preserve relationship edges.
- The project uses only HTML, CSS, Java, DSA, SQL, and MySQL; MySQL Connector/J is present only as the required database driver.
- Errors, empty states, privacy expectations, and data-integrity behavior are documented and tested.
