# Homework 2: SQL Queries — Medical Ward

**Student:** [Full Name]  
**Domain Variant:** Medical Ward


---


## Step 0: Software Installation

For this homework, I use IntelliJ DataGrip as the IDE and run MySQL 8.4 LTS server inside a Docker container. Both tools are installed and configured — DataGrip is connected to the MySQL instance running in Docker.

![DataGrip connected to MySQL server running in Docker](./img/step0/step0_datagrip_connected.png)

*Figure 1: DataGrip connected to MySQL.*


---


## Step 1: Mapping the Conceptual Model to Relational Schema

### 1.1 Input: Conceptual Model

**Input:** The conceptual model developed in the homework 1. 

The first diagram illustrates the primary entity-relationship structure, including the weak entities (`Bed`, `MedicalRecord`), the ternary relationship $R_6$ (Clinical Treatment), and the many-to-many relationship $R_7$ (MedicalRecord–MedicationInventory). The second diagram details the subsumption hierarchies (`Employee` $\rightarrow$ `MedicalStaff`/`SupportStaff` $\rightarrow$ `Doctor`/`Nurse`/`MedicalTechnician`).

![Main conceptual model from Homework 1](./img/step1/step1_conceptual_model_main.svg)

*Figure 1: Main conceptual model showing primary entity-relationship structure.*

![Subsumption hierarchy from Homework 1](./img/step1/step1_conceptual_model_hierarchy.svg)

*Figure 2: Subsumption hierarchies for the Employee entity type.*

---

### 1.2 Mapping Plan

The following rules govern the mapping of every element of the conceptual model to the relational schema:

- The database `medical_ward` is created as a container for the logical data schema.
- Every **Entity Type** is mapped to a **Relation (Table)**.
- Every **attribute** of an ET is mapped to a **column** of the corresponding table with an appropriate MySQL datatype.
- **Derived attributes** (`/occupancy`, `/age`) are not stored — they are omitted from the schema and computed at query time.
- **Composite attributes** (`name`) are flattened: each atomic part (`first_name`, `last_name`) becomes a separate column.
- The **multivalued attribute** `shifts` on `MedicalStaff` is extracted into a separate table `staff_shift`.
- The **multivalued attribute** `diagnosis` on `MedicalRecord` is extracted into a separate table `record_diagnosis`, following the same rule applied to `shifts`.
- **Candidate Keys** selected as PKs in HW1 are mapped to `PRIMARY KEY` constraints.
- **Weak entities** (`Bed`, `MedicalRecord`) receive composite PKs formed from their local identifier plus the migrated FK from the identifying parent.
- **Foreign keys** (from binary relationships and WET identification) are mapped using `FOREIGN KEY ... REFERENCES` constraints.
- **Cascade rules** are declared in the original DDL: `ON DELETE CASCADE` is applied to all identifying FKs of weak entities and to all FK-based subsumption hierarchy links, reflecting the existence-dependency encoded in the conceptual model. `ON UPDATE CASCADE` is applied where PK values of parent tables may be renumbered. `ON DELETE SET NULL` is applied to optional FKs where the child row should be retained with a null reference when the parent is removed.
- **Subsumption hierarchies** are mapped using the FK-based (table-per-type) strategy: each subclass has its own table whose PK is also a FK referencing the superclass table.
- **Classification Entity Types (CETs)** (`category`, `role`) are mapped as `ENUM` columns in the superclass table to enforce the $\{ \text{disjoint, complete} \}$ constraints.
- **M:N relationships** ($R_7$: MedicalRecord–MedicationInventory) and the **ternary relationship** ($R_6$: Clinical Treatment) are mapped to separate junction tables.

**Table creation order** (parent tables must exist before child tables that reference them via FK):

1. `ward` — no FKs (Primary Entity Type)
2. `patient` — no FKs
3. `employee` — FK $\rightarrow$ `ward`
4. `bed` — FK $\rightarrow$ `ward`; nullable FK $\rightarrow$ `patient` ($R_5$, $0..1$)
5. `medical_equipment` — FK $\rightarrow$ `ward`
6. `medication_inventory` — FK $\rightarrow$ `ward`
7. `medical_staff` — FK $\rightarrow$ `employee` (subsumption)
8. `support_staff` — FK $\rightarrow$ `employee` (subsumption)
9. `medical_record` — FK $\rightarrow$ `patient` (weak entity)
10. `record_diagnosis` — FK $\rightarrow$ `medical_record` (multivalued attribute)
11. `doctor` — FK $\rightarrow$ `medical_staff` (subsumption)
12. `nurse` — FK $\rightarrow$ `medical_staff` (subsumption)
13. `medical_technician` — FK $\rightarrow$ `medical_staff` (subsumption)
14. `staff_shift` — FK $\rightarrow$ `medical_staff` (multivalued attribute)
15. `treatment` — FK $\rightarrow$ `medical_staff`; FK $\rightarrow$ `medical_record` (ternary $R_6$)
16. `prescription` — FK $\rightarrow$ `medical_record`; FK $\rightarrow$ `medication_inventory` ($M:N$ $R_7$)

---

### 1.3 Detailed Mapping: `Employee` ET $\rightarrow$ `employee` Table

The `Employee` entity type is selected for the detailed mapping because it is the root of the two-level subsumption hierarchy and demonstrates all key mapping principles at once: PK mapping, FK migration from a relationship ($R_1$: Ward employs Employee), and the CET attribute encoding the disjoint/complete constraint.

| CM Element | Relational Element | MySQL Datatype | Constraint | Mapping Rationale |
|-----------|-------------------|----------------|-----------|-------------------|
| ET `Employee` | Table `employee` | — | — | Every ET maps to one relation |
| `staffID` (PK, candidate key) | `staff_id` | `INT UNSIGNED` | `PRIMARY KEY` | Unique identifier, non-null, maps directly to PK |
| `firstName` (atomic part of composite `name`) | `first_name` | `VARCHAR(50)` | `NOT NULL` | Composite name flattened into two atomic columns |
| `lastName` (atomic part of composite `name`) | `last_name` | `VARCHAR(50)` | `NOT NULL` | Composite name flattened into two atomic columns |
| `category` (CET: "Medical" / "Support") | `category` | `ENUM('Medical','Support')` | `NOT NULL` | CET maps to ENUM to enforce the $\{ \text{disjoint, complete} \}$ constraint; restricts column to exactly the two valid classification values |
| FK from $R_1$ (Ward $1..1$ — $1..*$ Employee) | `ward_number` | `INT UNSIGNED` | `NOT NULL`, `FK` $\rightarrow$ `ward(ward_number)` `ON UPDATE CASCADE` | Many-to-one side of $R_1$ migrates the Ward PK into Employee; NOT NULL enforces total participation; ON UPDATE CASCADE ensures that if a ward is renumbered the FK value propagates automatically |

**Explanation:** The `Employee` ET maps to a single `employee` table. The `staffID` candidate key becomes the PK (`staff_id`). The composite `name` attribute is decomposed into atomic `first_name` and `last_name` columns to satisfy 1NF. The CET `category` is stored as an ENUM column rather than a free-text string, which enforces the $\{ \text{disjoint, complete} \}$ constraint from HW1: only the two valid category values are accepted by the database engine, and the `NOT NULL` constraint ensures every employee is classified. The FK `ward_number` implements relationship $R_1$ by migrating the Ward PK into this table; the `NOT NULL` constraint reflects the total participation of `Employee` on the Ward side (every staff member must be assigned to exactly one ward). `ON UPDATE CASCADE` is declared so that any renumbering of a ward PK automatically propagates to all matching employee rows. The subclasses `MedicalStaff` and `SupportStaff` are mapped to separate tables (see Section 1.4) whose PKs are also FKs back to `employee`, implementing the FK-based subsumption strategy.

![Schema fragment for employee table in IDE](./img/step1/step1_schema_fragment_employee.png)

*Figure 3: Schema fragment for employee table in IDE.*


---

### 1.4 Remaining Entity Types (Mapped Similarly)

The mappings for all remaining entity types follow the same rules demonstrated in Section 1.3. The results are summarised below.

| Entity Type | Table | PK | FKs | Mapping Notes |
|------------|-------|----|-----|---------------|
| `Ward` | `ward` | `ward_number INT` | — | PET; columns: `specialty VARCHAR(100)`, `location VARCHAR(100)`, `capacity INT UNSIGNED`; derived `/occupancy` not stored |
| `Patient` | `patient` | `patient_id INT` | — | `mrn` added as UNIQUE; columns: `first_name VARCHAR(50)`, `last_name VARCHAR(50)`, `gender ENUM`, `date_of_birth DATE`; derived `/age` not stored |
| `MedicalStaff` | `medical_staff` | `staff_id INT` | `staff_id` $\rightarrow$ `employee` ON DELETE CASCADE | Subclass of Employee; `role` ENUM encodes second CET; `specialization VARCHAR(100)` stored here |
| `SupportStaff` | `support_staff` | `staff_id INT` | `staff_id` $\rightarrow$ `employee` ON DELETE CASCADE | Subclass of Employee; `department VARCHAR(100)` stored here |
| `Doctor` | `doctor` | `staff_id INT` | `staff_id` $\rightarrow$ `medical_staff` ON DELETE CASCADE | Subclass of MedicalStaff; `medical_license_number` stored here |
| `Nurse` | `nurse` | `staff_id INT` | `staff_id` $\rightarrow$ `medical_staff` ON DELETE CASCADE | Subclass of MedicalStaff; `certification_level` stored here |
| `MedicalTechnician` | `medical_technician` | `staff_id INT` | `staff_id` $\rightarrow$ `medical_staff` ON DELETE CASCADE | Subclass of MedicalStaff; `technical_skill_set` stored here |
| `Bed` (weak) | `bed` | `(ward_number, bed_id)` | `ward_number` $\rightarrow$ `ward` ON DELETE CASCADE; `patient_id` $\rightarrow$ `patient` ON DELETE SET NULL (nullable) | Composite PK; identifying FK has CASCADE (weak entity); optional FK uses SET NULL so bed becomes vacant if patient deleted |
| `MedicalEquipment` | `medical_equipment` | `equipment_id INT` | `ward_number` $\rightarrow$ `ward` | FK implements $R_3$; columns: `name VARCHAR(100)`, `type VARCHAR(100)`, `udi VARCHAR(50)` |
| `MedicationInventory` | `medication_inventory` | `stock_id INT` | `ward_number` $\rightarrow$ `ward` | FK implements $R_4$; columns: `identifier VARCHAR(50)`, `package_insert TEXT`, `expiration_date DATE` |
| `MedicalRecord` (weak) | `medical_record` | `(patient_id, record_id)` | `patient_id` $\rightarrow$ `patient` ON DELETE CASCADE | Composite PK; identifying FK has CASCADE (weak entity); columns: `admission_date DATETIME`, `discharge_date DATETIME` (nullable), `medical_history TEXT`, `treatments TEXT`; note: `treatments TEXT` is a free-text narrative attribute from the HW1 conceptual model storing a human-readable summary of care received — it is distinct from the structured `treatment` junction table which implements the ternary R6 relationship |
| `diagnosis` (multivalued attr on MedicalRecord) | `record_diagnosis` | `(patient_id, record_id, diagnosis)` | `(patient_id, record_id)` $\rightarrow$ `medical_record` ON DELETE CASCADE ON UPDATE CASCADE | Multivalued attribute extracted to separate table, same rule as `shifts` $\rightarrow$ `staff_shift` |
| `shifts` (multivalued attr on MedicalStaff) | `staff_shift` | `(staff_id, shift)` | `staff_id` $\rightarrow$ `medical_staff` ON DELETE CASCADE | Multivalued attribute extracted to separate table |
| $R_6$ Clinical Treatment (ternary) | `treatment` | `(staff_id, patient_id, record_id)` | `staff_id` $\rightarrow$ `medical_staff` ON DELETE CASCADE; `(patient_id, record_id)` $\rightarrow$ `medical_record` ON DELETE CASCADE | Ternary $M:N:1 \rightarrow$ junction table |
| $R_7$ MedicalRecord–MedicationInventory ($M:N$) | `prescription` | `(patient_id, record_id, stock_id)` | `(patient_id, record_id)` $\rightarrow$ `medical_record` ON DELETE CASCADE; `stock_id` $\rightarrow$ `medication_inventory` | $M:N$ relationship $\rightarrow$ junction table |

**Output:** Full logical model of the database

![Full database schema in IDE — all tables and relationships](./img/step1/step1_schema_full.svg)

*Figure 4: Full logical database schema mapped in the IDE.*


---


## Step 2: DDL Queries

**Input:** The logical database schema and mapping rules developed in Step 1, specifically the full planned relational structure shown in Figure 4.

### 2.1 CREATE DATABASE

**Query:**

```sql
CREATE DATABASE medical_ward;
USE medical_ward;
```

**Screenshot:**

![CREATE DATABASE execution result](./img/step2/step2_ddl_create_database.png)

*CREATE DATABASE execution.*

**Explanation:** This query initializes the database for the variant. The execution result confirms the container for the logical data schema is created successfully.

### 2.2 CREATE TABLE: ward

**Query:**

```sql
CREATE TABLE ward (
    ward_number INT UNSIGNED PRIMARY KEY,
    specialty   VARCHAR(100) NOT NULL,
    location    VARCHAR(100) NOT NULL,
    capacity    INT UNSIGNED NOT NULL
);
```

**Screenshot:**

![CREATE TABLE ward execution result](./img/step2/step2_ddl_create_ward.png)

*CREATE TABLE ward execution.*

**Explanation:** The DDL correctly reflects the logical schema by creating the primary entity type `ward`. The `ward_number` is defined as an `INT UNSIGNED` and set as the `PRIMARY KEY`. All stored attributes from the conceptual model are included: `specialty` captures the medical focus of the ward, `location` records the physical floor, and `capacity` stores the maximum bed count. The derived attribute `/occupancy` is correctly omitted as planned.

### 2.3 CREATE TABLE: patient

**Query:**

```sql
CREATE TABLE patient (
    patient_id    INT UNSIGNED PRIMARY KEY,
    mrn           VARCHAR(50)                  UNIQUE NOT NULL,
    first_name    VARCHAR(50)                  NOT NULL,
    last_name     VARCHAR(50)                  NOT NULL,
    gender        ENUM('Male','Female','Other') NOT NULL,
    date_of_birth DATE                         NOT NULL
);
```

**Screenshot:**

![CREATE TABLE patient execution result](./img/step2/step2_ddl_create_patient.png)

*CREATE TABLE patient execution.*

**Explanation:** This reflects the `Patient` entity type. `patient_id` acts as the `PRIMARY KEY`, and `mrn` is enforced with a `UNIQUE` constraint. The composite `name` attribute is flattened into atomic `first_name` and `last_name` columns. `gender` is stored as an `ENUM` to restrict values to the valid domain. `date_of_birth` is stored as `DATE`, enabling computation of the derived `/age` attribute at query time. The derived `/age` attribute is correctly excluded from stored columns.

### 2.4 CREATE TABLE: employee

**Query:**

```sql
CREATE TABLE employee (
    staff_id    INT UNSIGNED             PRIMARY KEY,
    first_name  VARCHAR(50)              NOT NULL,
    last_name   VARCHAR(50)              NOT NULL,
    category    ENUM('Medical','Support') NOT NULL,
    ward_number INT UNSIGNED             NOT NULL,
    FOREIGN KEY (ward_number) REFERENCES ward(ward_number)
        ON UPDATE CASCADE
);
```

**Screenshot:**

![CREATE TABLE employee execution result](./img/step2/step2_ddl_create_employee.png)

*CREATE TABLE employee execution.*

**Explanation:** As detailed in Step 1.3, this maps the `Employee` superclass. The composite `name` is flattened into atomic columns, the CET is enforced via the `ENUM` datatype, and total participation in $R_1$ is enforced via the `NOT NULL` constraint on the `ward_number` foreign key. `ON UPDATE CASCADE` is declared so that renumbering a ward PK automatically propagates to all matching employee rows, keeping referential integrity without extra `UPDATE` statements on `employee`. No `ON DELETE` rule is declared on `ward_number`; MySQL's default `ON DELETE RESTRICT` applies intentionally — a ward cannot be deleted while employees are assigned to it, which preserves referential integrity at the operational level.

### 2.5 CREATE TABLE: bed

**Query:**

```sql
CREATE TABLE bed (
    ward_number INT UNSIGNED,
    bed_id      INT UNSIGNED,
    patient_id  INT UNSIGNED NULL,
    number      INT UNSIGNED NOT NULL,
    status      BOOLEAN      NOT NULL DEFAULT FALSE,
    PRIMARY KEY (ward_number, bed_id),
    FOREIGN KEY (ward_number) REFERENCES ward(ward_number)
        ON DELETE CASCADE,
    FOREIGN KEY (patient_id) REFERENCES patient(patient_id)
        ON DELETE SET NULL
);
```

**Screenshot:**

![CREATE TABLE bed execution result](./img/step2/step2_ddl_create_bed.png)

*CREATE TABLE bed execution.*

**Explanation:** The weak entity `Bed` is mapped using a composite primary key formed from its local `bed_id` and the parent's `ward_number`. The stored attributes `number` (the visible bed label) and `status` (occupancy flag, `TRUE` = occupied) are included from the conceptual model. `status` defaults to `FALSE` reflecting a newly created unoccupied bed. `ON DELETE CASCADE` on the identifying FK `ward_number` reflects the existence-dependency of `Bed` on `Ward` from the conceptual model: if a ward is removed, all its beds are removed too. The optional FK `patient_id` uses `ON DELETE SET NULL` so that if a patient record is deleted the bed simply becomes vacant rather than being deleted — this correctly models the $0..1$ optional participation of `Patient` in $R_5$.

### 2.6 CREATE TABLE: medical_equipment

**Query:**

```sql
CREATE TABLE medical_equipment (
    equipment_id INT UNSIGNED PRIMARY KEY,
    ward_number  INT UNSIGNED NOT NULL,
    name         VARCHAR(100) NOT NULL,
    type         VARCHAR(100) NOT NULL,
    udi          VARCHAR(50)  NOT NULL,
    FOREIGN KEY (ward_number) REFERENCES ward(ward_number)
);
```

**Screenshot:**

![CREATE TABLE medical_equipment execution result](./img/step2/step2_ddl_create_medical_equipment.png)

*CREATE TABLE medical_equipment execution.*

**Explanation:** The DDL maps the `MedicalEquipment` entity, enforcing $R_3$ by making `ward_number` a non-null foreign key referencing the `ward` table. All stored attributes from the conceptual model are included: `name` for the device's common name, `type` for its category, and `udi` for the Unique Device Identifier. No `ON DELETE` rule is declared; MySQL's default `ON DELETE RESTRICT` applies intentionally — a ward cannot be deleted while equipment is assigned to it, reflecting that equipment must be explicitly reassigned or removed before a ward can be decommissioned.

### 2.7 CREATE TABLE: medication_inventory

**Query:**

```sql
CREATE TABLE medication_inventory (
    stock_id        INT UNSIGNED PRIMARY KEY,
    ward_number     INT UNSIGNED NOT NULL,
    identifier      VARCHAR(50)  NOT NULL,
    package_insert  TEXT,
    expiration_date DATE         NOT NULL,
    FOREIGN KEY (ward_number) REFERENCES ward(ward_number)
);
```

**Screenshot:**

![CREATE TABLE medication_inventory execution result](./img/step2/step2_ddl_create_medication_inventory.png)

*CREATE TABLE medication_inventory execution.*

**Explanation:** Maps the `MedicationInventory` entity. The `ward_number` foreign key implements relationship $R_4$, ensuring all stock belongs to a specific ward. All stored attributes from the conceptual model are included: `identifier` for the standard drug code, `package_insert` as `TEXT` for the medication instructions (nullable since not all batches require stored inserts), and `expiration_date` as `DATE` for the expiry. No `ON DELETE` rule is declared; MySQL's default `ON DELETE RESTRICT` applies intentionally — a ward cannot be deleted while medication stock is assigned to it, ensuring no orphaned stock records are left without a ward assignment.

### 2.8 CREATE TABLE: medical_staff

**Query:**

```sql
CREATE TABLE medical_staff (
    staff_id       INT UNSIGNED PRIMARY KEY,
    role           ENUM('Doctor','Nurse','Technician') NOT NULL,
    specialization VARCHAR(100) NOT NULL,
    FOREIGN KEY (staff_id) REFERENCES employee(staff_id)
        ON DELETE CASCADE
);
```

**Screenshot:**

![CREATE TABLE medical_staff execution result](./img/step2/step2_ddl_create_medical_staff.png)

*CREATE TABLE medical_staff execution.*

**Explanation:** Implements the FK-based subsumption strategy. The PK `staff_id` is also a FK referencing the `employee` superclass. The `role` CET is mapped as an `ENUM` to enforce disjoint/complete constraints. The `specialization` attribute is stored here as it is a shared attribute of `MedicalStaff` applicable across all its subclasses. `ON DELETE CASCADE` is declared because a `medical_staff` row is a specialisation of an `employee` row — it cannot exist without its superclass row, so deleting an employee must automatically delete the matching medical_staff record.

### 2.9 CREATE TABLE: support_staff

**Query:**

```sql
CREATE TABLE support_staff (
    staff_id   INT UNSIGNED PRIMARY KEY,
    department VARCHAR(100) NOT NULL,
    FOREIGN KEY (staff_id) REFERENCES employee(staff_id)
        ON DELETE CASCADE
);
```

**Screenshot:**

![CREATE TABLE support_staff execution result](./img/step2/step2_ddl_create_support_staff.png)

*CREATE TABLE support_staff execution.*

**Explanation:** Follows the same FK-based subsumption strategy as `medical_staff`, where `staff_id` acts as both the primary key and the foreign key to `employee`. The `department` attribute is the specific stored attribute of `SupportStaff` from the conceptual model. `ON DELETE CASCADE` is declared for the same reason as `medical_staff`: the subclass record has no meaning without its superclass row.

### 2.10 CREATE TABLE: medical_record

**Query:**

```sql
CREATE TABLE medical_record (
    patient_id      INT UNSIGNED,
    record_id       INT UNSIGNED,
    admission_date  DATETIME     NOT NULL,
    discharge_date  DATETIME     NULL,
    medical_history TEXT,
    treatments      TEXT,
    PRIMARY KEY (patient_id, record_id),
    FOREIGN KEY (patient_id) REFERENCES patient(patient_id)
        ON DELETE CASCADE
);
```

**Screenshot:**

![CREATE TABLE medical_record execution result](./img/step2/step2_ddl_create_medical_record.png)

*CREATE TABLE medical_record execution.*

**Explanation:** Maps the weak entity `MedicalRecord`. It receives a composite primary key using its local identifier (`record_id`) and the identifying parent's key (`patient_id` as FK). All stored attributes from the conceptual model are included: `admission_date` and `discharge_date` as `DATETIME` (discharge is nullable for currently admitted patients), `medical_history` and `treatments` as `TEXT`. The multivalued attribute `diagnosis` is not stored here — it is extracted into the separate `record_diagnosis` table (see Section 2.17). `ON DELETE CASCADE` is declared on the identifying FK `patient_id` because `MedicalRecord` is a weak entity: it cannot exist independently of the patient it belongs to, so deleting a patient must remove all their records. The `treatments TEXT` column stores a free-text clinical narrative carried over from the HW1 conceptual model and is not redundant with the `treatment` junction table (Section 2.15), which implements the structured ternary R6 relationship between staff, patients, and records — the junction table captures which medical staff member is linked to which record, while `treatments TEXT` stores the human-readable summary of care received.

### 2.11 CREATE TABLE: doctor

**Query:**

```sql
CREATE TABLE doctor (
    staff_id               INT UNSIGNED PRIMARY KEY,
    medical_license_number VARCHAR(100) NOT NULL UNIQUE,
    FOREIGN KEY (staff_id) REFERENCES medical_staff(staff_id)
        ON DELETE CASCADE
);
```

**Screenshot:**

![CREATE TABLE doctor execution result](./img/step2/step2_ddl_create_doctor.png)

*CREATE TABLE doctor execution.*

**Explanation:** Maps the second-level subclass `Doctor`. The PK is a FK to `medical_staff`, and the specific attribute `medical_license_number` is correctly stored here. `ON DELETE CASCADE` is declared because the `doctor` row is a specialisation of a `medical_staff` row and cannot exist without it — deleting a medical_staff member automatically removes their doctor record.

### 2.12 CREATE TABLE: nurse

**Query:**

```sql
CREATE TABLE nurse (
    staff_id            INT UNSIGNED PRIMARY KEY,
    certification_level VARCHAR(50)  NOT NULL,
    FOREIGN KEY (staff_id) REFERENCES medical_staff(staff_id)
        ON DELETE CASCADE
);
```

**Screenshot:**

![CREATE TABLE nurse execution result](./img/step2/step2_ddl_create_nurse.png)

*CREATE TABLE nurse execution.*

**Explanation:** Maps the subclass `Nurse`. `staff_id` links back to `medical_staff`, and the `certification_level` attribute is assigned an appropriate string datatype. `ON DELETE CASCADE` is declared for the same reason as `doctor`: the nurse row cannot exist without its parent medical_staff row.

### 2.13 CREATE TABLE: medical_technician

**Query:**

```sql
CREATE TABLE medical_technician (
    staff_id            INT UNSIGNED  PRIMARY KEY,
    technical_skill_set VARCHAR(255)  NOT NULL,
    FOREIGN KEY (staff_id) REFERENCES medical_staff(staff_id)
        ON DELETE CASCADE
);
```

**Screenshot:**

![CREATE TABLE medical_technician execution result](./img/step2/step2_ddl_create_medical_technician.png)

*CREATE TABLE medical_technician execution.*

**Explanation:** Maps the subclass `MedicalTechnician`, properly applying the foreign key relationship to the superclass and storing its specific attributes. `ON DELETE CASCADE` ensures the subclass record is removed when the parent medical_staff row is deleted.

### 2.14 CREATE TABLE: staff_shift

**Query:**

```sql
CREATE TABLE staff_shift (
    staff_id INT UNSIGNED,
    shift    VARCHAR(50),
    PRIMARY KEY (staff_id, shift),
    FOREIGN KEY (staff_id) REFERENCES medical_staff(staff_id)
        ON DELETE CASCADE
);
```

**Screenshot:**

![CREATE TABLE staff_shift execution result](./img/step2/step2_ddl_create_staff_shift.png)

*CREATE TABLE staff_shift execution.*

**Explanation:** The multivalued attribute `shifts` is extracted into this separate table. The composite PK combines the FK referencing the parent (`staff_id`) and the attribute value itself. `ON DELETE CASCADE` is declared so that all shift records for a staff member are automatically removed when the staff member is deleted — shift rows have no meaning without the person they belong to.

### 2.15 CREATE TABLE: treatment

**Query:**

```sql
CREATE TABLE treatment (
    staff_id   INT UNSIGNED,
    patient_id INT UNSIGNED,
    record_id  INT UNSIGNED,
    PRIMARY KEY (staff_id, patient_id, record_id),
    FOREIGN KEY (staff_id) REFERENCES medical_staff(staff_id)
        ON DELETE CASCADE,
    FOREIGN KEY (patient_id, record_id) REFERENCES medical_record(patient_id, record_id)
        ON DELETE CASCADE
);
```

**Screenshot:**

![CREATE TABLE treatment execution result](./img/step2/step2_ddl_create_treatment.png)

*CREATE TABLE treatment execution.*

**Explanation:** The ternary relationship $R_6$ (Clinical Treatment) is mapped to a junction table. The PK is a composite of the FKs from the participating entities (`medical_staff` and `medical_record`). `ON DELETE CASCADE` is declared on both FKs so that treatment records are automatically removed when either the associated staff member or the associated medical record is deleted, keeping the junction table free of orphaned rows.

### 2.16 CREATE TABLE: prescription

**Query:**

```sql
CREATE TABLE prescription (
    patient_id INT UNSIGNED,
    record_id  INT UNSIGNED,
    stock_id   INT UNSIGNED,
    PRIMARY KEY (patient_id, record_id, stock_id),
    FOREIGN KEY (patient_id, record_id) REFERENCES medical_record(patient_id, record_id)
        ON DELETE CASCADE,
    FOREIGN KEY (stock_id) REFERENCES medication_inventory(stock_id)
);
```

**Screenshot:**

![CREATE TABLE prescription execution result](./img/step2/step2_ddl_create_prescription.png)

*CREATE TABLE prescription execution.*

**Explanation:** The $M:N$ relationship $R_7$ is resolved via a junction table. It features a composite PK constructed from the composite FK to `medical_record` and the FK to `medication_inventory`. `ON DELETE CASCADE` is declared on the medical_record FK so that all prescription rows are removed when the associated record is deleted. No cascade is declared on the medication_inventory FK because a medication batch being removed from stock does not necessarily invalidate historical prescription records.

### 2.17 CREATE TABLE: record_diagnosis

**Query:**

```sql
CREATE TABLE record_diagnosis (
    patient_id INT UNSIGNED NOT NULL,
    record_id  INT UNSIGNED NOT NULL,
    diagnosis  VARCHAR(255) NOT NULL,
    PRIMARY KEY (patient_id, record_id, diagnosis),
    FOREIGN KEY (patient_id, record_id)
        REFERENCES medical_record(patient_id, record_id)
        ON DELETE CASCADE ON UPDATE CASCADE
);
```

**Screenshot:**

![CREATE TABLE record_diagnosis execution result](./img/step2/step2_ddl_create_record_diagnosis.png)

*CREATE TABLE record_diagnosis execution.*

**Explanation:** The multivalued attribute `diagnosis` on `MedicalRecord` is extracted into this separate table, applying the same mapping rule used for `shifts` → `staff_shift`. In HW1, `diagnosis` is explicitly classified as `{Atomic, Multi-valued, Stored}`, requiring its own relation. The composite PK `(patient_id, record_id, diagnosis)` ensures that the same diagnosis string cannot appear twice for the same medical record, while still allowing a single record to have multiple diagnoses. The composite FK references `medical_record(patient_id, record_id)` with `ON DELETE CASCADE ON UPDATE CASCADE` so that all diagnosis entries are automatically removed when their parent record is deleted or updated.

### 2.18 Final Output: Instantiated Database Schema

**Output:** Database with empty tables with their respective primary keys, foreign keys, and constraints for each ET instantiated (16 tables total). This final output directly corresponds to and correctly implements the full logical model provided in Step 1 (refer back to *Figure 4: Full logical database schema mapped in the IDE*).


---


## Step 3: Database Population

**Input:** The logical database schema and the empty `medical_ward` database instantiated in Step 2, comprising all 16 tables.

Sample data was generated with the assistance of Claude Sonnet 4.6 and manually verified for domain correctness and referential integrity.

### 3.1 Data Sufficiency Plan

The data across all 16 tables has been planned to satisfy the requirements for Steps 4–7:

- **Step 4 (Select):** The `doctor` and `nurse` tables have rows with a compatible single-column schema (`staff_id`), enabling Union, Intersection, and Difference queries across two genuinely different source relations ($R_1 \neq R_2$). The `ward` table has 3 rows and `medication_inventory` has 3 rows, producing 9 combinations for the Cartesian Product. The `employee` and `medical_staff` tables have enough rows with varied attribute values to demonstrate Selection, Projection, and ThetaJoin.
- **Step 5 (Insert):** Sufficient existing rows in `ward`, `employee`, and `medical_staff` to demonstrate simple and complex INSERT operations without violating uniqueness constraints. An existing row in `patient` provides the target for a REPLACE demonstration.
- **Step 6 (Update):** The `employee` table has a FK (`ward_number`) referencing `ward` with `ON UPDATE CASCADE`, supporting a cascade UPDATE of the ward PK that propagates to employee records.
- **Step 7 (Delete):** The `employee` $\rightarrow$ `medical_staff` $\rightarrow$ `doctor` FK chain with `ON DELETE CASCADE` supports a CASCADE DELETE: deleting an `employee` row automatically removes the linked `medical_staff` and `doctor` rows.

### 3.2 Data Files and Upload Order

**Upload order** (tables providing FK values must be populated first, following the order from Step 1.2):

`ward` $\rightarrow$ `patient` $\rightarrow$ `employee` $\rightarrow$ `bed` $\rightarrow$ `medical_equipment` $\rightarrow$ `medication_inventory` $\rightarrow$ `medical_staff` $\rightarrow$ `support_staff` $\rightarrow$ `medical_record` $\rightarrow$ `record_diagnosis` $\rightarrow$ `doctor` $\rightarrow$ `nurse` $\rightarrow$ `medical_technician` $\rightarrow$ `staff_shift` $\rightarrow$ `treatment` $\rightarrow$ `prescription`

`record_diagnosis` is loaded after `medical_record` because it holds a composite FK referencing `medical_record(patient_id, record_id)`.

Before loading, external file access is enabled:

```sql
SET GLOBAL local_infile = 1;
```

Also all files were copied to the docker container:

```bash
docker cp ./database-content/. db-hw2-mysql:var/lib/mysql-files/
```

---

#### Table: ward

**CSV file `ward.csv`:**

```csv
1,Cardiology,Floor 2,10
2,Neurology,Floor 3,8
3,Pediatrics,Floor 1,12
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/ward.csv'
INTO TABLE ward
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for ward](./img/step3/step3_load_ward.png)

*LOAD execution for ward.*

**Table content screenshot:**

![ward table contents after population](./img/step3/step3_table_ward.png)

*Contents of the ward table.*

**Explanation:** 3 wards loaded with all stored attributes: ward 1 (Cardiology, Floor 2, capacity 10), ward 2 (Neurology, Floor 3, capacity 8), ward 3 (Pediatrics, Floor 1, capacity 12). All subsequent tables referencing `ward_number` will use values from {1, 2, 3}, guaranteeing referential integrity. Three distinct wards are sufficient to support multi-ward filtering in select queries, a non-trivial Cartesian Product, and a cascade UPDATE that propagates to child records.

---

#### Table: patient

**CSV file `patient.csv`:**

```csv
1,MRN-001,Oleksiy,Melnyk,Male,1985-03-12
2,MRN-002,Natalia,Kravchenko,Female,1990-07-24
3,MRN-003,Vasyl,Tkachenko,Male,1978-11-05
4,MRN-004,Iryna,Moroz,Female,2001-02-18
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/patient.csv'
INTO TABLE patient
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for patient](./img/step3/step3_load_patient.png)

*LOAD execution for patient.*

**Table content screenshot:**

![patient table contents after population](./img/step3/step3_table_patient.png)

*Contents of the patient table.*

**Explanation:** 4 patients loaded with full demographic data: unique MRN values, first and last names, gender, and date of birth. FK alignment: `patient_id` values 1–4 will be referenced as FKs by `bed.patient_id` and `medical_record.patient_id`. Four patients are sufficient to cover bed occupancy, multiple medical records per patient, and cascade delete scenarios in Steps 6–7.

---

#### Table: employee

**CSV file `employee.csv`:**

```csv
1,Anna,Kovalenko,Medical,1
2,Ivan,Shevchenko,Medical,1
3,Olena,Petrenko,Medical,2
4,Dmytro,Savchenko,Medical,2
5,Mykola,Bondarenko,Support,1
6,Iryna,Lysenko,Support,2
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/employee.csv'
INTO TABLE employee
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for employee](./img/step3/step3_load_employee.png)

*LOAD execution for employee.*

**Table content screenshot:**

![employee table contents after population](./img/step3/step3_table_employee.png)

*Contents of the employee table.*

**Explanation:** 6 employees loaded: staff_id 1–4 are Medical category (will become medical_staff subclass entries); staff_id 5–6 are Support (will become support_staff entries). All `ward_number` values (1 and 2) exist in `ward` — referential integrity confirmed. Six rows are sufficient to populate both subsumption subclasses, support ward-level filtering in select queries, and provide the multi-level FK chain required for cascade operations.

---

#### Table: bed

**CSV file `bed.csv`:**

```csv
1,1,1,101,1
1,2,2,102,1
2,1,3,201,1
2,2,\N,202,0
3,1,\N,301,0
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/bed.csv'
INTO TABLE bed
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
(ward_number, bed_id, @p, number, status)
SET patient_id = NULLIF(@p, '\\N');
```

**Execution result screenshot:**

![LOAD execution result for bed](./img/step3/step3_load_bed.png)

*LOAD execution for bed.*

**Table content screenshot:**

![bed table contents after population](./img/step3/step3_table_bed.png)

*Contents of the bed table.*

**Explanation:** 5 beds loaded across 3 wards. Beds (1,1), (1,2), and (2,1) are occupied (status=1) by patients 1, 2, and 3 respectively with their visible bed numbers 101, 102, and 201. Beds (2,2) and (3,1) are unoccupied (status=0, patient_id=NULL) with numbers 202 and 301. The variable `@p` handles the NULL patient_id entries using `NULLIF`. FK alignment confirmed for all non-null `patient_id` values. Five rows are sufficient to represent both occupied and vacant beds across multiple wards.

---

#### Table: medical_equipment

**CSV file `medical_equipment.csv`:**

```csv
1,1,Ventilator A,Respiratory,UDI-EQ-001
2,1,ECG Monitor,Cardiac,UDI-EQ-002
3,2,MRI Scanner,Imaging,UDI-EQ-003
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/medical_equipment.csv'
INTO TABLE medical_equipment
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for medical_equipment](./img/step3/step3_load_medical_equipment.png)

*LOAD execution for medical_equipment.*

**Table content screenshot:**

![medical_equipment table contents after population](./img/step3/step3_table_medical_equipment.png)

*Contents of the medical_equipment table.*

**Explanation:** 3 equipment items loaded with all stored attributes: 2 in ward 1 (Ventilator A, ECG Monitor) and 1 in ward 2 (MRI Scanner), each with a name, type, and UDI. FK alignment confirmed (`ward_number` values 1 and 2 exist in `ward`). Three rows across two wards are sufficient to confirm the optional participation of the Ward–Equipment relationship — ward 3 intentionally has no equipment.

---

#### Table: medication_inventory

**CSV file `medication_inventory.csv`:**

```csv
1,1,NDC-12345,Take twice daily,2026-12-31
2,2,NDC-67890,Take once daily,2027-06-30
3,1,NDC-11223,Take three times daily,2026-09-15
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/medication_inventory.csv'
INTO TABLE medication_inventory
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for medication_inventory](./img/step3/step3_load_medication_inventory.png)

*LOAD execution for medication_inventory.*

**Table content screenshot:**

![medication_inventory table contents after population](./img/step3/step3_table_medication_inventory.png)

*Contents of the medication_inventory table.*

**Explanation:** 3 stock items loaded with all stored attributes: drug codes (NDC-12345, NDC-67890, NDC-11223), package insert instructions, and expiration dates. Stock_id 1 and 3 are in ward 1, stock_id 2 in ward 2. FK alignment confirmed. Three rows are sufficient to produce a meaningful Cartesian Product with `ward` and to ensure all stock items are referenced by at least one prescription row.

---

#### Table: medical_staff

**CSV file `medical_staff.csv`:**

```csv
1,Doctor,Cardiology
2,Doctor,Neurology
3,Nurse,Intensive Care
4,Technician,Radiology
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/medical_staff.csv'
INTO TABLE medical_staff
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for medical_staff](./img/step3/step3_load_medical_staff.png)

*LOAD execution for medical_staff.*

**Table content screenshot:**

![medical_staff table contents after population](./img/step3/step3_table_medical_staff.png)

*Contents of the medical_staff table.*

**Explanation:** 4 medical staff loaded with role and specialization: 2 Doctors (staff_id 1 — Cardiology, staff_id 2 — Neurology), 1 Nurse (staff_id 3 — Intensive Care), 1 Technician (staff_id 4 — Radiology). All `staff_id` values match Medical employees in `employee`. Four rows are sufficient to cover all three clinical roles, produce a duplicate role value needed for the Distinct Projection query, and populate the downstream `doctor`, `nurse`, and `medical_technician` subclass tables.

---

#### Table: support_staff

**CSV file `support_staff.csv`:**

```csv
5,Administration
6,Maintenance
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/support_staff.csv'
INTO TABLE support_staff
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for support_staff](./img/step3/step3_load_support_staff.png)

*LOAD execution for support_staff.*

**Table content screenshot:**

![support_staff table contents after population](./img/step3/step3_table_support_staff.png)

*Contents of the support_staff table.*

**Explanation:** 2 support staff loaded with department information: staff_id 5 in Administration, staff_id 6 in Maintenance. FK alignment confirmed: staff_id 5 and 6 correspond to Support category employees in `employee`. Two rows are sufficient to complete the first-level subsumption hierarchy, ensuring every employee is classified into either `medical_staff` or `support_staff`.

---

#### Table: medical_record

**CSV file `medical_record.csv`:**

```csv
1,1,2025-01-10 08:00:00,\N,Hypertension,ECG monitoring
2,1,2025-01-12 09:00:00,2025-01-20 11:00:00,Migraine,Pain management
3,1,2025-01-15 07:30:00,\N,Epilepsy,Neurological assessment
3,2,2024-11-01 10:00:00,2024-11-10 14:00:00,Fracture,Orthopedic care
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/medical_record.csv'
INTO TABLE medical_record
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n'
(patient_id, record_id, admission_date, @d, medical_history, treatments)
SET discharge_date = NULLIF(@d, '\\N');
```

**Execution result screenshot:**

![LOAD execution result for medical_record](./img/step3/step3_load_medical_record.png)

*LOAD execution for medical_record.*

**Table content screenshot:**

![medical_record table contents after population](./img/step3/step3_table_medical_record.png)

*Contents of the medical_record table.*

**Explanation:** 4 records loaded with all stored attributes. Patients 1 and 3 have a `NULL` discharge_date (still admitted); patients 2 and 3 (record 2) have been discharged. The variable `@d` handles the NULL discharge_date entries using `NULLIF`, the same technique as the nullable `patient_id` in `bed`. Patient 3 has two records, demonstrating the 1-to-many Patient–MedicalRecord relationship. The `diagnosis` values shown in `medical_history` are stored as text summaries; the formal multivalued `diagnosis` attribute is loaded separately into `record_diagnosis`. FK alignment confirmed for all `patient_id` values.

---

#### Table: record_diagnosis

**CSV file `record_diagnosis.csv`:**

```csv
1,1,Hypertension
2,1,Migraine
3,1,Epilepsy
3,1,Hypertension
3,2,Femur Fracture
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/record_diagnosis.csv'
INTO TABLE record_diagnosis
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for record_diagnosis](./img/step3/step3_load_record_diagnosis.png)

*LOAD execution for record_diagnosis.*

**Table content screenshot:**

![record_diagnosis table contents after population](./img/step3/step3_table_record_diagnosis.png)

*Contents of the record_diagnosis table.*

**Explanation:** 5 diagnosis records loaded. Patient 3's record 1 has two diagnoses (Epilepsy and Hypertension), directly demonstrating the multivalued nature of the `diagnosis` attribute that motivated extracting it into a separate table — a single medical record can have multiple diagnoses stored as individual rows. All `(patient_id, record_id)` pairs match existing rows in `medical_record` — referential integrity confirmed. The composite PK `(patient_id, record_id, diagnosis)` correctly prevents the same diagnosis from being duplicated for the same record while allowing multiple different diagnoses per record.

---

#### Table: doctor

**CSV file `doctor.csv`:**

```csv
1,LIC-UA-10234
2,LIC-UA-10235
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/doctor.csv'
INTO TABLE doctor
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for doctor](./img/step3/step3_load_doctor.png)

*LOAD execution for doctor.*

**Table content screenshot:**

![doctor table contents after population](./img/step3/step3_table_doctor.png)

*Contents of the doctor table.*

**Explanation:** 2 doctors loaded with unique license numbers. FK alignment confirmed (staff_id 1 and 2 have role 'Doctor' in `medical_staff`). Two rows are sufficient to form a non-empty $R_1$ for the Union, Intersection, and Difference queries, and to provide FK entries for the cascade DELETE chain in Step 7.

---

#### Table: nurse

**CSV file `nurse.csv`:**

```csv
3,RN-Level-II
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/nurse.csv'
INTO TABLE nurse
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for nurse](./img/step3/step3_load_nurse.png)

*LOAD execution for nurse.*

**Table content screenshot:**

![nurse table contents after population](./img/step3/step3_table_nurse.png)

*Contents of the nurse table.*

**Explanation:** 1 nurse loaded. FK alignment confirmed (staff_id 3 has role 'Nurse' in `medical_staff`). One row is sufficient to form a non-empty $R_2$ that is fully disjoint from $R_1 = \text{doctor}$, enabling meaningful Union, Intersection, and Difference results.

---

#### Table: medical_technician

**CSV file `medical_technician.csv`:**

```csv
4,Cardiac Monitoring
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/medical_technician.csv'
INTO TABLE medical_technician
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for medical_technician](./img/step3/step3_load_medical_technician.png)

*LOAD execution for medical_technician.*

**Table content screenshot:**

![medical_technician table contents after population](./img/step3/step3_table_medical_technician.png)

*Contents of the medical_technician table.*

**Explanation:** 1 medical technician loaded. FK alignment confirmed (staff_id 4 has role 'Technician' in `medical_staff`). One row is sufficient to complete the second-level specialization hierarchy, ensuring all 4 Medical staff members are classified and the $\{ \text{disjoint, complete} \}$ constraint from HW1 is satisfied at the data level.

---

#### Table: staff_shift

**CSV file `staff_shift.csv`:**

```csv
1,Morning
2,Night
3,Morning
3,Evening
4,Night
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/staff_shift.csv'
INTO TABLE staff_shift
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for staff_shift](./img/step3/step3_load_staff_shift.png)

*LOAD execution for staff_shift.*

**Table content screenshot:**

![staff_shift table contents after population](./img/step3/step3_table_staff_shift.png)

*Contents of the staff_shift table.*

**Explanation:** 5 shift records loaded. Staff member 3 (nurse) has two shifts (Morning and Evening), demonstrating the multivalued nature of this extracted attribute. FK alignment confirmed for all `staff_id` values. Five rows across three distinct shift values are sufficient to support shift-level filtering queries and to confirm that the composite PK correctly allows multiple shifts per person.

---

#### Table: treatment

**CSV file `treatment.csv`:**

```csv
1,1,1
2,2,1
3,3,1
1,3,2
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/treatment.csv'
INTO TABLE treatment
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for treatment](./img/step3/step3_load_treatment.png)

*LOAD execution for treatment.*

**Table content screenshot:**

![treatment table contents after population](./img/step3/step3_table_treatment.png)

*Contents of the treatment table.*

**Explanation:** 4 treatment records loaded. All FK pairs validated: staff_id values 1, 2, 3 exist in `medical_staff`; all `(patient_id, record_id)` pairs exist in `medical_record`. Four rows are sufficient to demonstrate the many-to-many semantics of the ternary $R_6$ relationship and to provide dependent rows that will be removed during cascade delete operations in Step 7.

---

#### Table: prescription

**CSV file `prescription.csv`:**

```csv
1,1,1
2,1,2
3,1,3
3,2,1
```

**Query:**

```sql
LOAD DATA INFILE '/var/lib/mysql-files/prescription.csv'
INTO TABLE prescription
FIELDS TERMINATED BY ','
LINES TERMINATED BY '\n';
```

**Execution result screenshot:**

![LOAD execution result for prescription](./img/step3/step3_load_prescription.png)

*LOAD execution for prescription.*

**Table content screenshot:**

![prescription table contents after population](./img/step3/step3_table_prescription.png)

*Contents of the prescription table.*

**Explanation:** 4 prescriptions loaded. All FK pairs validated: `(patient_id, record_id)` values match `medical_record`; `stock_id` values 1–3 exist in `medication_inventory`. Four rows are sufficient to cover all stock items and to provide dependent rows that are removed during cascade delete operations in Step 7.

**Output:** Database with all 16 tables populated with the `LOAD DATA` queries provided above.


---


## Step 4: Simple SELECT Queries

**Input:**

- The logical schema of the database developed in the step 1.
- The populated `medical_ward` database from step 3.

---

### 4.1 Union Query

**Natural language description:** Retrieve all `staff_id` values that belong to either a doctor or a nurse — every clinical specialist registered in the medical ward.

**Relational Algebra:** $R = R_1 \cup R_2$, where $R_1 = \text{doctor(staff\_id)}$, $R_2 = \text{nurse(staff\_id)}$

**Input tables:**

`doctor` ($R_1$):

| staff_id | medical_license_number |
|----------|------------------------|
| 1        | LIC-UA-10234           |
| 2        | LIC-UA-10235           |

`nurse` ($R_2$):

| staff_id | certification_level |
|----------|---------------------|
| 3        | RN-Level-II         |

**Query:**

```sql
SELECT staff_id FROM doctor

UNION

SELECT staff_id FROM nurse;
```

**Output — Execution result screenshot:**

![Union query result](./img/step4/step4_union_result.png)

*Union query result.*

**Explanation of correctness:** The `UNION` operator returns all distinct `staff_id` values from both source relations. $R_1$ contributes $\{1, 2\}$ and $R_2$ contributes $\{3\}$, so $R_1 \cup R_2 = \{1, 2, 3\}$ and it is exactly what we got as the result of the query, so it is correct. Also since `doctor` and `nurse` are genuinely distinct relations in the schema ($R_1 \neq R_2$), the bonus condition is satisfied.

---

### 4.2 Intersection Query

**Natural language description:** Retrieve all `staff_id` values that are simultaneously classified as both a doctor and a nurse — any staff member appearing in both the `doctor` and `nurse` tables.

**Relational Algebra:** $R = R_1 \cap R_2$, where $R_1 = \text{doctor(staff\_id)}$, $R_2 = \text{nurse(staff\_id)}$

**Input tables:**

`doctor` ($R_1$):

| staff_id | medical_license_number |
|----------|------------------------|
| 1        | LIC-UA-10234           |
| 2        | LIC-UA-10235           |

`nurse` ($R_2$):

| staff_id | certification_level |
|----------|---------------------|
| 3        | RN-Level-II         |

**Query:**

```sql
SELECT staff_id FROM doctor

INTERSECT

SELECT staff_id FROM nurse;
```

**Output — Execution result screenshot:**

![Intersection query execution result](./img/step4/step4_intersection_result.png)

*Intersection query result.*

**Explanation of correctness:** The `INTERSECT` operator returns only `staff_id` values present in *both* $R_1$ and $R_2$. $R_1 = \{1, 2\}$ and $R_2 = \{3\}$ are completely disjoint, so $R_1 \cap R_2 = \varnothing$ and it is exactly what we got as the result of the query, so it is correct. Also since `doctor` and `nurse` are genuinely distinct relations in the schema ($R_1 \neq R_2$), the bonus condition is satisfied.

---

### 4.3 Difference Query

**Natural language description:** Retrieve all `staff_id` values that are classified as doctors but not as nurses ($R_1 \setminus R_2$). The non-commutativity of set difference is demonstrated by also computing $R_2 \setminus R_1$.

**Relational Algebra:** $R = R_1 \setminus R_2$ (and $R = R_2 \setminus R_1$ for non-commutativity proof)

**Input tables:**

`doctor` ($R_1$):

| staff_id | medical_license_number |
|----------|------------------------|
| 1        | LIC-UA-10234           |
| 2        | LIC-UA-10235           |

`nurse` ($R_2$):

| staff_id | certification_level |
|----------|---------------------|
| 3        | RN-Level-II         |

**Queries:**

```sql
SELECT staff_id FROM doctor

EXCEPT

SELECT staff_id FROM nurse;
```

```sql
SELECT staff_id FROM nurse

EXCEPT

SELECT staff_id FROM doctor;
```

**Output — Execution result screenshots:**

![Difference query R1\\R2 execution result](./img/step4/step4_difference_r1_r2_result.png)

*Difference query $R_1 \setminus R_2$ result.*

![Difference query R2\\R1 execution result](./img/step4/step4_difference_r2_r1_result.png)

*Difference query $R_2 \setminus R_1$ result.*

**Explanation of correctness:** The `EXCEPT` operator returns rows present in $R_1$ but absent in $R_2$. Because $R_1 = \{1, 2\}$ and $R_2 = \{3\}$ are disjoint, $R_1 \setminus R_2 = R_1 = \{1, 2\}$ — both doctors are retained. Symmetrically, $R_2 \setminus R_1 = R_2 = \{3\}$ — the single nurse is retained. The two results are different ($\{1, 2\}$ vs $\{3\}$), confirming that set difference is non-commutative ($R_1 \setminus R_2 \neq R_2 \setminus R_1$). It is exactly what we got as the result of the two queries, so they are correct. Also since `doctor` and `nurse` are genuinely distinct relations in the schema ($R_1 \neq R_2$), the bonus condition is satisfied.

---

### 4.4 Cartesian Product Query

**Natural language description:** Generate all possible combinations of wards and medication stock items, pairing every ward with every item in the medication inventory regardless of their actual FK assignment.

**Relational Algebra:** $R = R_1 \times R_2$, where $R_1 = \text{ward}$, $R_2 = \text{medication\_inventory}$

**Input tables:**

`ward` ($R_1$):

| ward_number | specialty  | location | capacity |
|-------------|------------|----------|----------|
| 1           | Cardiology | Floor 2  | 10       |
| 2           | Neurology  | Floor 3  | 8        |
| 3           | Pediatrics | Floor 1  | 12       |

`medication_inventory` ($R_2$):

| stock_id | ward_number | identifier | package_insert         | expiration_date |
|----------|-------------|------------|------------------------|-----------------|
| 1        | 1           | NDC-12345  | Take twice daily       | 2026-12-31      |
| 2        | 2           | NDC-67890  | Take once daily        | 2027-06-30      |
| 3        | 1           | NDC-11223  | Take three times daily | 2026-09-15      |

**Query:**

```sql
SELECT w.ward_number      AS ward_number,
       w.specialty        AS ward_specialty,
       w.location         AS ward_location,
       w.capacity         AS ward_capacity,
       mi.stock_id        AS stock_id,
       mi.ward_number     AS stock_home_ward,
       mi.identifier      AS drug_code,
       mi.package_insert  AS instructions,
       mi.expiration_date AS expires
FROM ward AS w
CROSS JOIN medication_inventory AS mi;
```

**Output — Execution result screenshot:**

![Cartesian product query execution result](./img/step4/step4_cartesian_result.png)

*Cartesian product query result.*

**Explanation of correctness:** `CROSS JOIN` produces every ordered pair from $R_1 \times R_2$. With $|R_1| = 3$ and $|R_2| = 3$, the result contains $|R_1| \times |R_2| = 9$ rows, as confirmed by the output. Each of the three wards (1, 2, 3) is paired with each of the three stock items (stock_id 1, 2, 3). All attributes from both source relations are present in the result, reflecting the full schema of $R_1 \times R_2$.

---

### 4.5 Selection Query

**Natural language description:** Find all employees of the Medical category who are assigned to ward 1.

**Relational Algebra:** $R = \sigma_{(category = 'Medical' \land ward\_number = 1)}(\text{employee})$

**Input table:**

`employee`:

| staff_id | first_name | last_name  | category | ward_number |
|----------|------------|------------|----------|-------------|
| 1        | Anna       | Kovalenko  | Medical  | 1           |
| 2        | Ivan       | Shevchenko | Medical  | 1           |
| 3        | Olena      | Petrenko   | Medical  | 2           |
| 4        | Dmytro     | Savchenko  | Medical  | 2           |
| 5        | Mykola     | Bondarenko | Support  | 1           |
| 6        | Iryna      | Lysenko    | Support  | 2           |

**Query:**

```sql
SELECT *
FROM employee
WHERE category = 'Medical'
  AND ward_number = 1;
```

**Output — Execution result screenshot:**

![Selection query execution result](./img/step4/step4_selection_result.png)

*Selection query result.*

**Explanation of correctness:** The selection predicate `category = 'Medical' AND ward_number = 1` filters all 6 rows of `employee` to retain only those satisfying both conditions. Employees with staff_id 3 and 4 are Medical-category but assigned to ward 2, so the `ward_number = 1` predicate excludes them. Employees with staff_id 5 and 6 are in ward 1 but belong to the Support category, so the `category = 'Medical'` predicate excludes them. Only Anna Kovalenko (staff_id 1) and Ivan Shevchenko (staff_id 2) satisfy both predicates simultaneously. It is the same as the result of the query so it is correct.

---

### 4.6 Projection Query

**Natural language description:** List all clinical roles present in the medical staff — first with duplicates retained (plain projection), then with duplicates eliminated (distinct projection) — to demonstrate the practical difference between the two.

**Relational Algebra:**
- Plain projection: $\pi_{role}(\text{medical\_staff})$
- Distinct projection: $\Pi_{role}(\text{medical\_staff})$

**Input table:**

`medical_staff`:

| staff_id | role       | specialization |
|----------|------------|----------------|
| 1        | Doctor     | Cardiology     |
| 2        | Doctor     | Neurology      |
| 3        | Nurse      | Intensive Care |
| 4        | Technician | Radiology      |

**Queries:**

Plain projection:
```sql
SELECT role
FROM medical_staff;
```

Distinct projection:
```sql
SELECT DISTINCT role
FROM medical_staff;
```

**Output — Execution result screenshots:**

![Plain projection query execution result](./img/step4/step4_projection_plain_result.png)

*Plain projection query result.*

![Distinct projection query execution result](./img/step4/step4_projection_distinct_result.png)

*Distinct projection query result.*

**Explanation of correctness:** The plain `SELECT role` should return all 4 rows from the `role` column, preserving the duplicate `Doctor` entry (both staff_id 1 and staff_id 2 hold the Doctor role). The `SELECT DISTINCT role` should eliminate duplicates, collapsing the two `Doctor` rows into one, and produces 3 unique role values: `Doctor`, `Nurse`, and `Technician`. The reduction from 4 rows to 3 rows confirms that `DISTINCT` correctly removes exactly one duplicate. Both results of the queries are consistent with what was expected so queries are correct.

---

### 4.7 ThetaJoin Query

**Natural language description:** Retrieve the combined employee profile and clinical role of every medical staff member who is **not** assigned to ward 2, by joining the `employee` and `medical_staff` tables under a compound theta condition: staff IDs must match (equality) **and** the ward must differ from ward 2 (inequality).

**Relational Algebra:** $R = \text{employee} \bowtie_{\theta} \text{medical\_staff}$, where $\theta : (\text{employee.staff\_id} = \text{medical\_staff.staff\_id}) \land (\text{employee.ward\_number} \neq 2)$

**Input tables:**

`employee` ($R_1$):

| staff_id | first_name | last_name  | category | ward_number |
|----------|------------|------------|----------|-------------|
| 1        | Anna       | Kovalenko  | Medical  | 1           |
| 2        | Ivan       | Shevchenko | Medical  | 1           |
| 3        | Olena      | Petrenko   | Medical  | 2           |
| 4        | Dmytro     | Savchenko  | Medical  | 2           |
| 5        | Mykola     | Bondarenko | Support  | 1           |
| 6        | Iryna      | Lysenko    | Support  | 2           |

`medical_staff` ($R_2$):

| staff_id | role       | specialization |
|----------|------------|----------------|
| 1        | Doctor     | Cardiology     |
| 2        | Doctor     | Neurology      |
| 3        | Nurse      | Intensive Care |
| 4        | Technician | Radiology      |

**Query:**

```sql
SELECT e.staff_id,
       e.first_name,
       e.last_name,
       e.ward_number,
       ms.role,
       ms.specialization
FROM employee AS e, medical_staff AS ms
WHERE e.staff_id = ms.staff_id
  AND e.ward_number <> 2;
```

**Output — Execution result screenshot:**

![ThetaJoin query execution result](./img/step4/step4_thetajoin_result.png)

*ThetaJoin query result.*

**Explanation of correctness:** A ThetaJoin is formally defined as a Cartesian product followed by a selection under predicate $\theta$. The SQL form `FROM $R_1$, $R_2$ WHERE $\theta$` makes this two-phase structure explicit. The equality condition `e.staff_id = ms.staff_id` narrows the cross product to the 4 matched pairs where an employee row corresponds to a medical staff row (staff_id 1, 2, 3, 4). The inequality condition `e.ward_number <> 2` then eliminates staff_id 3 (Olena Petrenko, Nurse, ward 2) and staff_id 4 (Dmytro Savchenko, Technician, ward 2). Support staff (staff_id 5 and 6) are absent from `medical_staff` entirely and therefore produce no matching pairs regardless of the ward condition. The two remaining rows — Anna Kovalenko (Doctor, Cardiology, ward 1) and Ivan Shevchenko (Doctor, Neurology, ward 1) — are the only tuples that satisfy both components of $\theta$ simultaneously. It is exactly what we got as the result of the query, so it is correct.

---

**Output:** Results of the 7 relational algebra operations which were conducted and conclusions about their correctness.


---


## Step 5: Add New Data — INSERT and REPLACE Queries

**Input:**

- The logical schema of the database developed in the step 1.
- The populated `medical_ward` database from step 3.

The three queries below demonstrate: (5.1) a simple single-table `INSERT`, (5.2) a complex multi-table `INSERT` that spans the full FK chain from `ward` down through the subsumption hierarchy to `doctor`, and (5.3) a `REPLACE` query with an explicit comparison against `INSERT` to make the behavioural difference visible.

---

### 5.1 Simple INSERT Query

**Natural language description:** Add a new ward (ward number 4, specialty Oncology, located on Floor 4, capacity 15) to the hospital.

**Input table schema and data — `ward` before insertion:**

| ward_number | specialty  | location | capacity |
|-------------|------------|----------|----------|
| 1           | Cardiology | Floor 2  | 10       |
| 2           | Neurology  | Floor 3  | 8        |
| 3           | Pediatrics | Floor 1  | 12       |

**Query:**

```sql
INSERT INTO ward (ward_number, specialty, location, capacity)
VALUES (4, 'Oncology', 'Floor 4', 15);
```

**Output — Execution result screenshot:**

![Simple INSERT execution result](./img/step5/step5_insert_simple_execution.png)

*Simple INSERT execution result.*

**Output — Table content after INSERT screenshot:**

![ward table after simple INSERT](./img/step5/step5_insert_simple_result.png)

*Contents of the ward table after simple INSERT.*

**Explanation of correctness:** The `INSERT INTO ward` statement appends a single new row with all required column values. The `ward_number` column is the `PRIMARY KEY` (`INT UNSIGNED`), so the engine validates uniqueness before writing. Because no row with `ward_number = 4` existed prior to this statement, the insert succeeds and the table grows from 3 to 4 rows. The new row is visible in the table content screenshot as the last entry. It is exactly what we got as the result of a query so it is correct.

---

### 5.2 Complex INSERT Query — Multi-Table Insert with FK Values

**Natural language description:** Register a brand-new doctor, Sofiia Hryshchenko (staff_id 7), who is assigned to the newly created ward 4 and specialises in Cardiology with medical licence `LIC-UA-10236`. This requires inserting rows in correct FK dependency order into three related tables: `employee` $\rightarrow$ `medical_staff` $\rightarrow$ `doctor`.

**Input tables schema and current data:**

`employee` (before insertion):

| staff_id | first_name | last_name  | category | ward_number |
|----------|------------|------------|----------|-------------|
| 1        | Anna       | Kovalenko  | Medical  | 1           |
| 2        | Ivan       | Shevchenko | Medical  | 1           |
| 3        | Olena      | Petrenko   | Medical  | 2           |
| 4        | Dmytro     | Savchenko  | Medical  | 2           |
| 5        | Mykola     | Bondarenko | Support  | 1           |
| 6        | Iryna      | Lysenko    | Support  | 2           |

`medical_staff` (before insertion):

| staff_id | role       | specialization |
|----------|------------|----------------|
| 1        | Doctor     | Cardiology     |
| 2        | Doctor     | Neurology      |
| 3        | Nurse      | Intensive Care |
| 4        | Technician | Radiology      |

`doctor` (before insertion):

| staff_id | medical_license_number |
|----------|------------------------|
| 1        | LIC-UA-10234           |
| 2        | LIC-UA-10235           |

**FK dependency chain:** `ward(ward_number = 4)` must exist before inserting into `employee`; `employee(staff_id = 7)` must exist before inserting into `medical_staff`; `medical_staff(staff_id = 7)` must exist before inserting into `doctor`. Ward 4 was created in Step 5.1, so the root FK is already satisfied.

**Query:**

```sql
INSERT INTO employee (staff_id, first_name, last_name, category, ward_number)
VALUES (7, 'Sofiia', 'Hryshchenko', 'Medical', 4);

INSERT INTO medical_staff (staff_id, role, specialization)
VALUES (7, 'Doctor', 'Cardiology');

INSERT INTO doctor (staff_id, medical_license_number)
VALUES (7, 'LIC-UA-10236');
```

**Output — Execution result screenshots:**

![Complex INSERT execution](./img/step5/step5_insert_complex_execution.png)

*Complex INSERT execution.*

**Output — Table content screenshots after all three INSERTs:**

![employee table after complex INSERT](./img/step5/step5_insert_complex_employee_result.png)

*Contents of the employee table after complex INSERT.*

![medical_staff table after complex INSERT](./img/step5/step5_insert_complex_medical_staff_result.png)

*Contents of the medical_staff table after complex INSERT.*

![doctor table after complex INSERT](./img/step5/step5_insert_complex_doctor_result.png)

*Contents of the doctor table after complex INSERT.*

**Explanation of correctness:** The three `INSERT` statements are executed in strict FK dependency order. Inserting into `employee` first satisfies the FK constraint in `medical_staff` (`staff_id` $\rightarrow$ `employee.staff_id`). Inserting into `medical_staff` second satisfies the FK constraint in `doctor` (`staff_id` $\rightarrow$ `medical_staff.staff_id`). Reversing this order would cause a foreign-key violation and abort the transaction. Each statement inserts exactly one new row, confirmed by the "1 row affected" messages in the execution screenshots. After all three statements: `employee` grows from 6 to 7 rows, `medical_staff` from 4 to 5 rows, and `doctor` from 2 to 3 rows. The results of the queries are consistent with the expected ones so they are correct.

---

### 5.3 REPLACE Query and Comparison with INSERT

#### 5.3.1 Background: INSERT vs REPLACE

`INSERT` and `REPLACE` differ in their behaviour when a row with a conflicting `PRIMARY KEY` (or `UNIQUE` key) value already exists in the target table:

| Behaviour | `INSERT` | `REPLACE` |
|-----------|----------|-----------|
| No conflict (key is new) | Inserts the new row | Inserts the new row |
| Conflict (key already exists) | **Fails** with `Duplicate entry` error | **Deletes** the existing row, then **inserts** the new row |
| Net effect on row count | +1 (on success) | +1 if key was new; 0 net (+1 insert −1 delete) if key existed |

In practice, `REPLACE` is equivalent to `DELETE` + `INSERT` when a conflict is detected. This has important implications: any columns **not specified** in the `REPLACE` statement will receive their default value (or `NULL`) rather than retaining the old value — a common source of accidental data loss.

#### 5.3.2 Demonstrating INSERT Conflict (before REPLACE)

To make the difference concrete, we first attempt to re-insert patient `patient_id = 2` using a plain `INSERT` to prove it fails.

**Input table — `patient` current state:**

| patient_id | mrn     | first_name | last_name  | gender | date_of_birth |
|------------|---------|------------|------------|--------|---------------|
| 1          | MRN-001 | Oleksiy    | Melnyk     | Male   | 1985-03-12    |
| 2          | MRN-002 | Natalia    | Kravchenko | Female | 1990-07-24    |
| 3          | MRN-003 | Vasyl      | Tkachenko  | Male   | 1978-11-05    |
| 4          | MRN-004 | Iryna      | Moroz      | Female | 2001-02-18    |

**Conflicting INSERT query (expected to fail):**

```sql
INSERT INTO patient (patient_id, mrn, first_name, last_name, gender, date_of_birth)
VALUES (2, 'MRN-002-UPDATED', 'Natalia', 'Kravchenko', 'Female', '1990-07-24');
```

**Output — Execution result screenshot (error):**

![INSERT conflict execution result — Duplicate entry error](./img/step5/step5_insert_conflict_execution.png)

*INSERT conflict execution result.*

**Explanation:** The `INSERT` statement is rejected by the MySQL engine because `patient_id = 2` is already present and `patient_id` is the `PRIMARY KEY`. No row is modified and the table remains unchanged.

#### 5.3.3 REPLACE Query (resolves the conflict)

**Natural language description:** Update the medical record number of patient 4 to a corrected value `MRN-004-CORRECTED` (simulating a data-correction scenario where the patient is already registered). Patient 4 is chosen because it has no child rows in `bed` or `medical_record`, which prevents the FK-related deletion error that `REPLACE` would otherwise trigger.

**Query:**

```sql
REPLACE INTO patient (patient_id, mrn, first_name, last_name, gender, date_of_birth)
VALUES (4, 'MRN-004-CORRECTED', 'Iryna', 'Moroz', 'Female', '2001-02-18');
```

**Output — Execution result screenshot:**

![REPLACE execution result](./img/step5/step5_replace_execution.png)

*REPLACE execution result.*

**Output — Table content after REPLACE screenshot:**

![patient table after REPLACE](./img/step5/step5_replace_result.png)

*Contents of the patient table after REPLACE.*

**Explanation of correctness:** `REPLACE INTO patient VALUES (4, 'MRN-004-CORRECTED', ...)` detects a `PRIMARY KEY` conflict on `patient_id = 4`, deletes the existing row `(4, 'MRN-004', 'Iryna', 'Moroz', 'Female', '2001-02-18')`, and inserts the replacement row with the corrected MRN value. The "2 rows affected" message confirms both the delete and insert phases executed. The table still contains 4 rows — the row count is unchanged because one row was removed and one was added — but the `mrn` value for patient 4 has been corrected. Patients 1–3 are untouched. The result of the query is the same as expected behaviour so the query is correct. This directly contrasts with the failed `INSERT` in Section 5.3.2: `INSERT` refuses to overwrite an existing row and raises a duplicate-key error, whereas `REPLACE` silently replaces it.

---

**Output:** Database with new records which were inserted to the tables.


---


## Step 6: Update Data

**Input:**

- The logical schema of the database developed in the step 1.
- The `medical_ward` database from after population (step 3) and insertion of the new data (step 5).

The two queries below demonstrate: (6.1) a simple single-table `UPDATE` that modifies a non-key attribute, and (6.2) a cascade `UPDATE` that modifies a `PRIMARY KEY` value in a parent table and automatically propagates the change to the `FOREIGN KEY` column in a child table via `ON UPDATE CASCADE`.

---

### 6.1 Simple UPDATE Query

**Natural language description:** The nurse Olena Petrenko (staff_id = 3) has completed an advanced certification programme and her certification level must be promoted from `RN-Level-II` to `RN-Level-III`.

**Input table — `nurse` before UPDATE:**

| staff_id | certification_level |
|----------|---------------------|
| 3        | RN-Level-II         |

**Query:**

```sql
UPDATE nurse
SET certification_level = 'RN-Level-III'
WHERE staff_id = 3;
```

**Output — Execution result screenshot:**

![Simple UPDATE execution result](./img/step6/step6_update_simple_execution.png)

*Simple UPDATE execution result.*

**Output — Table content after UPDATE screenshot:**

![nurse table after simple UPDATE](./img/step6/step6_update_simple_result.png)

*Contents of the nurse table after simple UPDATE.*

**Explanation of correctness:** The `UPDATE` targets exactly the row where `staff_id = 3` — the only row in `nurse`. The `SET` clause replaces the `certification_level` value from `RN-Level-II` to `RN-Level-III`. The "1 row affected" message in the execution output confirms that precisely one row was modified. The result of the query matches the expected result so the query is correct.

---

### 6.2 Cascade UPDATE Query — Primary Key Updated in Parent, Foreign Key Cascades to Child

**Objective:** This subsection demonstrates a cascade `UPDATE` that modifies a `PRIMARY KEY` value in the `ward` parent table and automatically propagates the new value into the `ward_number` `FOREIGN KEY` column of the `employee` child table, without any additional `UPDATE` statement on `employee`. The `ON UPDATE CASCADE` rule was declared in the original DDL (Step 2.4), so no schema alteration is required before running this query.

**Natural language description:** Renumber ward 4 to ward 40 to reflect a hospital wing reassignment. All employees currently assigned to ward 4 must automatically be reassigned to ward 40.

**Input table schema and data before update:**

`ward`:

| ward_number | specialty  | location | capacity |
|-------------|------------|----------|----------|
| 1           | Cardiology | Floor 2  | 10       |
| 2           | Neurology  | Floor 3  | 8        |
| 3           | Pediatrics | Floor 1  | 12       |
| 4           | Oncology   | Floor 4  | 15       |

`employee`:

| staff_id | first_name | last_name   | category | ward_number |
|----------|------------|-------------|----------|-------------|
| 1        | Anna       | Kovalenko   | Medical  | 1           |
| 2        | Ivan       | Shevchenko  | Medical  | 1           |
| 3        | Olena      | Petrenko    | Medical  | 2           |
| 4        | Dmytro     | Savchenko   | Medical  | 2           |
| 5        | Mykola     | Bondarenko  | Support  | 1           |
| 6        | Iryna      | Lysenko     | Support  | 2           |
| 7        | Sofiia     | Hryshchenko | Medical  | 4           |

Ward 4 is the target for the renumbering: it was created in Step 5.1 and is referenced only by `employee` (staff_id = 7). No rows in `bed`, `medical_equipment`, or `medication_inventory` reference `ward_number = 4`, so those FK constraints will not be triggered.

**Query:**

```sql
UPDATE ward
SET ward_number = 40
WHERE ward_number = 4;
```

**Output — Execution result screenshot:**

![Cascade UPDATE execution result](./img/step6/step6_update_cascade_execution.png)

*Cascade UPDATE execution result.*

**Output — `ward` table after CASCADE UPDATE screenshot:**

![ward table after cascade UPDATE](./img/step6/step6_update_cascade_ward_result.png)

*Contents of the ward table after cascade UPDATE.*

**Output — `employee` table after CASCADE UPDATE screenshot:**

![employee table after cascade UPDATE](./img/step6/step6_update_cascade_employee_result.png)

*Contents of the employee table after cascade UPDATE.*

**Explanation of correctness:** A single `UPDATE ward SET ward_number = 40 WHERE ward_number = 4` is issued. The MySQL engine detects that `employee.ward_number` has an `ON UPDATE CASCADE` constraint referencing `ward.ward_number`. It therefore automatically updates every `employee` row whose `ward_number` equals the old value `4` to the new value `40` — no additional `UPDATE` on `employee` is needed. The screenshots confirm:

- In `ward`, the row `(4, 'Oncology', 'Floor 4', 15)` has been replaced by `(40, 'Oncology', 'Floor 4', 15)` — the PK has changed. All other ward rows (1, 2, 3) are untouched.

- In `employee`, staff_id = 7 (Sofiia Hryshchenko) now shows `ward_number = 40`. This change was applied automatically by the `ON UPDATE CASCADE` mechanism, not by an explicit `UPDATE employee` statement. All other employee rows (staff_id 1–6) retain their original `ward_number` values, confirming that the cascade was selective and affected only the row that matched the old FK value.

The key point demonstrated by this query is that `ON UPDATE CASCADE` keeps referential integrity consistent across the parent–child relationship when PK values change, without requiring the application to issue multiple coordinated `UPDATE` statements.

---

**Output:** Database some records of the tables of which were updated with the queries above.


---


## Step 7: Delete Data

**Input:** The `medical_ward` database after Steps 3–6.

The two queries below demonstrate: (7.1) a simple single-table `DELETE` that removes rows satisfying a criterion from one leaf table, and (7.2) a cascade `DELETE` that removes a row from a parent table and automatically propagates the deletion through a multi-level FK chain to two child tables via `ON DELETE CASCADE`.

---

### 7.1 Simple DELETE Query

**Natural language description:** Remove the Evening shift assignment of staff member 3 from the `staff_shift` table.

**Input table — `staff_shift` before DELETE:**

| staff_id | shift   |
|----------|---------|
| 1        | Morning |
| 2        | Night   |
| 3        | Morning |
| 3        | Evening |
| 4        | Night   |

The target row is `(staff_id = 3, shift = 'Evening')`. `staff_shift` is a leaf table — no other table has a FK referencing it and the delete is straightforward.

**Query:**

```sql
DELETE FROM staff_shift
WHERE staff_id = 3
  AND shift = 'Evening';
```

**Output — Execution result screenshot:**

![Simple DELETE execution result](./img/step7/step7_delete_simple_execution.png)

*Simple DELETE execution result.*

**Output — Table content after DELETE screenshot:**

![staff_shift table after simple DELETE](./img/step7/step7_delete_simple_result.png)

*Contents of the staff_shift table after simple DELETE.*

**Explanation of correctness:** The `DELETE` statement targets exactly the row satisfying both predicates `staff_id = 3 AND shift = 'Evening'`. The "1 row affected" message confirms that precisely one row was removed. After the deletion, staff member 3 retains the Morning shift row — only the Evening shift entry is gone. All other rows (staff_id 1, 2, 4) are untouched. Because `staff_shift` has no child tables referencing it, no cascade rules fire and no other tables are affected. The result is fully consistent with the pre-delete state shown above.

---

### 7.2 Cascade DELETE Query — Deletion from Parent Propagates Through FK Chain to Multiple Child Tables

The FK dependency chain is: `doctor.staff_id` $\rightarrow$ `medical_staff.staff_id` $\rightarrow$ `employee.staff_id`. Both FK constraints in this chain were declared with `ON DELETE CASCADE` in the original DDL (Step 2.8 and Step 2.11), so the cascade propagates automatically without any schema alteration.

**Natural language description:** Remove the record of doctor Sofiia Hryshchenko (staff_id = 7) from the hospital system entirely. Deleting her from `employee` must automatically remove her `medical_staff` and `doctor` rows via the cascade chain, so that no orphaned subclass records remain.

**Input tables — before DELETE:**

`employee`:

| staff_id | first_name | last_name   | category | ward_number |
|----------|------------|-------------|----------|-------------|
| 1        | Anna       | Kovalenko   | Medical  | 1           |
| 2        | Ivan       | Shevchenko  | Medical  | 1           |
| 3        | Olena      | Petrenko    | Medical  | 2           |
| 4        | Dmytro     | Savchenko   | Medical  | 2           |
| 5        | Mykola     | Bondarenko  | Support  | 1           |
| 6        | Iryna      | Lysenko     | Support  | 2           |
| 7        | Sofiia     | Hryshchenko | Medical  | 40          |

`medical_staff`:

| staff_id | role       | specialization |
|----------|------------|----------------|
| 1        | Doctor     | Cardiology     |
| 2        | Doctor     | Neurology      |
| 3        | Nurse      | Intensive Care |
| 4        | Technician | Radiology      |
| 7        | Doctor     | Cardiology     |

`doctor`:

| staff_id | medical_license_number |
|----------|------------------------|
| 1        | LIC-UA-10234           |
| 2        | LIC-UA-10235           |
| 7        | LIC-UA-10236           |

Staff member 7 is the doctor registered in Step 5.2. She has no rows in `staff_shift` or `treatment`, so the cascade will only touch the three tables in her direct FK chain.

**Query:**

```sql
DELETE FROM employee
WHERE staff_id = 7;
```

**Output — Execution result screenshot:**

![Cascade DELETE execution result](./img/step7/step7_delete_cascade_execution.png)

*Cascade DELETE execution result.*

**Output — `employee` table after CASCADE DELETE screenshot:**

![employee table after cascade DELETE](./img/step7/step7_delete_cascade_employee_result.png)

*Contents of the employee table after cascade DELETE.*

**Output — `medical_staff` table after CASCADE DELETE screenshot:**

![medical_staff table after cascade DELETE](./img/step7/step7_delete_cascade_medical_staff_result.png)

*Contents of the medical_staff table after cascade DELETE.*

**Output — `doctor` table after CASCADE DELETE screenshot:**

![doctor table after cascade DELETE](./img/step7/step7_delete_cascade_doctor_result.png)

*Contents of the doctor table after cascade DELETE.*

**Explanation of correctness:** A single `DELETE FROM employee WHERE staff_id = 7` is issued. The MySQL engine processes the cascade chain in order:

- The row `(7, 'Sofiia', 'Hryshchenko', 'Medical', 40)` is deleted from `employee`. This triggers the `ON DELETE CASCADE` on `medical_staff.staff_id`.

- The matching row `(7, 'Doctor', 'Cardiology')` is automatically deleted from `medical_staff`. This in turn triggers the `ON DELETE CASCADE` on `doctor.staff_id`.

- The matching row `(7, 'LIC-UA-10236')` is automatically deleted from `doctor`. No further FK chains exist beyond this level.

The three screenshots confirm that all three tables have lost their `staff_id = 7` row. `employee` returns from 7 to 6 rows, `medical_staff` from 5 to 4 rows, and `doctor` from 3 to 2 rows. No rows are orphaned — the FK-based subsumption hierarchy is fully consistent after the deletion. The rows for staff_id 1–6 in `employee`, staff_id 1–4 in `medical_staff`, and staff_id 1–2 in `doctor` are entirely untouched, confirming that the cascade was selective and affected only the target staff member.

---

**Output:** Database some records of the tables of which were deleted with the queries above.


---


## Step 8: Conclusive Remarks

MySQL was a good fit for the medical ward domain. `PRIMARY KEY`, `FOREIGN KEY`, and `ENUM` constraints let the database enforce the rules from the conceptual model directly, without any extra code. The set-theoretic operators (`UNION`, `INTERSECT`, `EXCEPT`, `CROSS JOIN`) mapped directly to relational algebra, making the Step 4 queries easy to write and read. `ON UPDATE CASCADE` and `ON DELETE CASCADE` were especially useful: a single `DELETE FROM employee` automatically removed the linked rows in `medical_staff` and `doctor`, and a single `UPDATE ward` updated all matching employee records. Declaring these cascade rules in the original DDL — rather than adding them later — meant that the delete and update demonstrations required no schema alterations before running, keeping the workflow clean and consistent.

IntelliJ DataGrip connected to MySQL running in Docker was convenient. The schema diagram made FK relationships easy to see, and the console showed timestamped execution results that were simple to screenshot for the report.

One problem came up during the work: the `REPLACE` statement failed with a foreign-key error when the target row had child rows in other tables, because `REPLACE` deletes the old row first. This was fixed by choosing a patient with no child rows. The issue made the behavior of MySQL's referential integrity more clear in practice.


---