# SDP4J: A Schema-First Lightweight Persistence Framework for Java

**Author:** Amar Jahiji
**Institution:** South East European University (SEEU) — Faculty of Contemporary Sciences and Technologies
**Programme:** BSc in Computer Sciences
**Mentor:** Prof. Jaumin Ajdari
**Year:** 2026

> This page is the full project documentation for SDP4J, adapted from the bachelor capstone thesis.
> For installation and a quick start, see the [README](https://github.com/amarjahiji/SDP4J).

---

## Contents

- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
  - [1.1 Background and Motivation](#11-background-and-motivation)
  - [1.2 Problem Statement](#12-problem-statement)
  - [1.3 Proposed Solution](#13-proposed-solution)
  - [1.4 Importance of Work](#14-importance-of-work)
  - [1.5 Expected Results](#15-expected-results)
  - [1.6 Structure of the Document](#16-structure-of-the-document)
- [2. Related Work](#2-related-work)
  - [2.1 Heavyweight ORMs and the Critique of Their Complexity](#21-heavyweight-orms-and-the-critique-of-their-complexity)
  - [2.2 Lighter Java Persistence Tools](#22-lighter-java-persistence-tools)
  - [2.3 The Industry Shift Back to Simpler Persistence](#23-the-industry-shift-back-to-simpler-persistence)
  - [2.4 Database Migration Tools](#24-database-migration-tools)
  - [2.5 Cross-Language Comparators](#25-cross-language-comparators)
- [3. Methodology](#3-methodology)
  - [3.1 From problem to design constraints](#31-from-problem-to-design-constraints)
  - [3.2 Technology and platform choices](#32-technology-and-platform-choices)
  - [3.3 System architecture](#33-system-architecture)
  - [3.4 The schema-first data model](#34-the-schema-first-data-model)
  - [3.5 Migration methodology](#35-migration-methodology)
  - [3.6 Query methodology](#36-query-methodology)
  - [3.7 End-to-end solution flow](#37-end-to-end-solution-flow)
  - [3.8 Data acquisition and handling](#38-data-acquisition-and-handling)
  - [3.9 Validation methodology](#39-validation-methodology)
- [4. Implementation and Results](#4-implementation-and-results)
  - [4.1 Project structure and build](#41-project-structure-and-build)
  - [4.2 The client](#42-the-client)
  - [4.3 Annotation mapping](#43-annotation-mapping)
  - [4.4 DDL generation](#44-ddl-generation)
  - [4.5 The migration engine](#45-the-migration-engine)
  - [4.6 The low-level layer (SPS4J)](#46-the-low-level-layer-sps4j)
  - [4.7 The high-level layer (SQ4J)](#47-the-high-level-layer-sq4j)
  - [4.8 Validation and results](#48-validation-and-results)
  - [4.9 Discussion](#49-discussion)
- [5. Conclusions](#5-conclusions)
  - [5.1 Achievements](#51-achievements)
  - [5.2 Limitations](#52-limitations)
  - [5.3 Future work](#53-future-work)
- [Bibliography](#bibliography)

---

## Abstract

Java backend applications today have two main options for talking to a relational database. The first is JDBC, the low-level API that ships with the Java platform. The second is a full object-relational mapping framework like Hibernate or Jakarta Persistence (JPA). JDBC is supposed to be the simple option, but in practice it forces the developer to write the same boilerplate over and over: open a connection, prepare a statement, bind parameters with question marks, iterate a result set, map columns to fields by hand, and clean up resources correctly even when something fails. Hibernate and JPA remove most of this boilerplate, but they replace it with a large new layer of concepts that the developer has to learn on top of Java and SQL. They also tend to do everything at once, which adds complexity that small and medium projects do not need. Lighter tools exist, such as jOOQ for type-safe SQL building or MyBatis for SQL mapping, but each of these solves only one part of the problem and still leaves the developer to combine several tools to cover migrations, mappings, and queries.

This thesis proposes SDP4J (Simple Data Persistence for Java), a schema-first lightweight persistence framework aimed at small to medium Java projects. The goal is to be a jack of all trades for this size of project: one tool that gives a developer everything they need to get up and running quickly, without forcing them to learn a third large concept on top of Java and SQL. SDP4J is built on a simple principle: if you know Java and SQL and you do not like unnecessary complexity, you already know how to use it. The framework is delivered as a library that applications can depend on.

It is built around three pillars. The first is annotation-based mapping between Java classes and database tables, where the annotations match real SQL features one-to-one (nullability, uniqueness, foreign keys, cascades, indexes, defaults) instead of inventing new vocabulary. The second, and the most distinctive, is a code-driven migration system that treats the annotated classes as the authoritative description of the schema and splits every change by how dangerous it is: additive changes that are always safe — creating tables, adding columns, foreign keys, and indexes — are derived automatically by comparing the mapped classes against the live database, while destructive or altering changes that are not — dropping, renaming, retyping, and relaxing constraints — must be declared explicitly as ordered Java calls. Every applied change is recorded in a history table so it runs exactly once, and the whole operation executes inside a single PostgreSQL transaction under an advisory lock taken before the comparison, so concurrent instances are safe and a failure leaves the schema untouched. This hybrid occupies a gap the existing tools leave open: Flyway and Liquibase require every change to be written by hand, while Hibernate's schema auto-update derives every change automatically at the cost of being unsafe in production. The third pillar is a two-layer query interface: a low-level layer that wraps JDBC and removes its repetitive parts, and a high-level fluent layer for the common cases (select, insert, update, delete, join).

PostgreSQL is the initial target dialect. This is a deliberate choice, because PostgreSQL supports transactional Data Definition Language (DDL), which means a failed migration can be rolled back atomically and the database is never left in a half-changed state. The expected result is a working library that demonstrates the schema-first model end-to-end and that compares favorably with raw JDBC and with Hibernate on equivalent operations: substantially less boilerplate than JDBC, substantially less conceptual overhead than Hibernate, and the three core needs of a small-to-medium project covered by a single tool. The detailed methodology, implementation, and evaluation are presented in the later chapters of this document.

---

## 1. Introduction

### 1.1 Background and Motivation

Every Java backend that talks to a relational database must choose how to bridge two worlds: the object model of the program and the table model of the database. The standard low-level answer is JDBC [1], which gives the developer direct control over connections, statements, result sets, and transactions, and leaves everything else to the application. This is a clean design on paper, but in real code it produces a lot of repetition. A simple read of one record from one table requires opening a connection, preparing a statement, binding parameters by position with question-mark placeholders, executing the query, walking the result set, mapping each column to the right field on a Java object by hand, and making sure resources are closed in a finally block or a try-with-resources statement. Even after adding helpers, a typical mid-sized backend ends up with hundreds of these blocks, each one a chance to leak a connection or to introduce a subtle SQL injection through string concatenation.

To address this, the Java ecosystem developed object-relational mapping (ORM) frameworks. Hibernate, created by Gavin King in 2001 and later standardised as the Java Persistence API and now Jakarta Persistence [2], is by far the most widely used. Hibernate lets the developer mark Java classes with annotations, after which the framework takes care of generating SQL, mapping rows to objects, tracking changes, and managing transactions. The productivity gains are real, and Hibernate is genuinely powerful. But that power comes at a cost. The framework introduces its own large set of concepts on top of Java and SQL: persistence contexts, entity lifecycle states, lazy loading proxies, dirty checking, first and second level caches, flush modes, dialect-specific tuning, fetch strategies, and a query language of its own. In practice, using Hibernate well requires book-length references such as Mihalcea's *High-Performance Java Persistence* [3], and the same author has documented that `LazyInitializationException` is one of the most common exceptions Hibernate users encounter, often signalling that the developer should have used a Data Transfer Object (DTO) projection instead of an entity in the first place [4].

There is a well-known critique of this approach in the literature. Neward called ORM "the Vietnam of computer science" [5] and listed several strategies for dealing with the underlying problem, one of which is manual mapping with metadata-driven assistance, and Atwood's blog post on the same theme is one of the most cited articles in the ORM debate [6]. Eder, the creator of jOOQ, has spent more than a decade arguing publicly that ORMs train developers to think in object graphs and to hide SQL, when SQL is in fact a good and expressive language that does not need to be hidden [7], [8]. The point is not that Hibernate is badly built; it is that Hibernate tries to do everything at once, and trying to do everything at once adds complexity that smaller projects do not need.

Lighter tools exist in the Java world, but they each solve only one part of the problem. jOOQ provides type-safe SQL building from a generated schema, and it does this very well, but it is essentially a SQL DSL and leaves migrations and mapping to other tools [9]. MyBatis pairs Java mapper interfaces with hand-written SQL statements, but it puts those statements in XML files or in long annotation strings, which is its own form of friction [10]. Jdbi is a thin and pleasant wrapper over JDBC, but it deliberately does not try to be more than that [11]. A developer building a small or medium project who chooses any of these tools usually ends up combining it with a separate migration tool such as Flyway [12] or Liquibase [13], and possibly with another tool for connection pooling and a fourth for query building. The setup overhead grows quickly, and the developer is back to learning several tools instead of one.

### 1.2 Problem Statement

The core problem this thesis addresses is that the Java persistence landscape does not currently offer a single tool that fits small and medium projects well. JDBC is too low-level: it is technically simple but practically exhausting, full of repetitive boilerplate and awkward features such as positional question-mark parameters that make complex statements hard to read. Hibernate is the opposite: it removes the boilerplate but adds so much machinery that the developer now has to learn a third large concept on top of Java and SQL just to do basic CRUD. The lighter tools mentioned above each handle one slice of the problem well but force the developer to assemble several pieces themselves.

There are a few specific issues that come up repeatedly when working with the dominant ORM approach and that motivate the design of SDP4J. The first is the unnecessary multiplication of object representations. In a typical Hibernate project, the same conceptual record exists in three forms: as a row in the database, as a managed entity in the persistence context, and as a DTO used to talk to the outside world. Keeping these in sync, and remembering which one is in scope at any given moment, is a recurring source of bugs. The right answer, in this thesis's view, is simpler: have one direct mapping between a class and a table, and use DTOs for any other view of the data. DTOs are cheap, and a project does not need to spare them.

The second issue is the magical generation of repository methods from method names. Spring Data and similar frameworks let a developer declare a method called `findFirstByLastNameAndCreatedAtAfterOrderByIdDesc` and have the framework parse the name and generate the SQL. This feels clever the first time it works, but in practice it is more confusing than helpful: developers have to keep a reference book open just to remember which method name maps to which behaviour, and the parsing fails at runtime when the method name is wrong. The third issue is the surprising semantics of annotations like `@Transactional`, which can quietly cause an in-memory mutation to be flushed to the database without an explicit save, leaving readers of the code wondering why the update happened. The fourth is the awkwardness of relationship mapping in JPA, where a single one-to-many association between two classes requires a careful choice between several mapping strategies and inheritance models. Each of these issues, taken alone, is small. Taken together, they make the dominant ORM a tool that requires significant ongoing investment from every developer who works with it.

### 1.3 Proposed Solution

SDP4J, Simple Data Persistence for Java, is proposed as a third option that sits between JDBC and the heavyweight ORMs. The guiding principle is that the relational schema is authoritative and the framework should make the schema visible rather than hide it. SDP4J is intended to be a jack of all trades for small and medium projects: it covers mappings, migrations, and querying in a single tool, and it does so with minimal setup so a developer can move from an empty project to a working data layer in a small number of steps.

The framework is delivered as a library that an application depends on like any other dependency and that exposes a client object as the entry point to all persistence operations. The client can be initialised in two ways: by passing a JDBC URL, username, and password directly, in which case SDP4J configures sensible default connection pooling and other settings, or by passing a custom `DataSource`, for developers who want full control over how the underlying connection is managed.

Architecturally, SDP4J is built around three pillars. The first is annotation-based mapping. A Java class is annotated to describe the table it represents, and each field is annotated to describe the column it maps to. The annotations cover real SQL features directly: primary keys, nullability, uniqueness, foreign keys with their on-delete rules, indexes, and column defaults. Column types are not annotated separately; they are inferred from the Java field type — `String` becomes `VARCHAR(255)` (or `VARCHAR(n)` when a field carries `@Length(n)`), `Long` becomes `BIGINT`, `BigDecimal` becomes `NUMERIC`, `Instant` and `LocalDateTime` become `TIMESTAMP`, `UUID` becomes `UUID` — which keeps the mapping terse and avoids restating in an annotation what the field already declares. The names follow standard SQL terminology rather than inventing framework-specific vocabulary. There is one mapped class per table, and DTOs are used freely for any other view the application needs.

The second pillar is a code-driven migration system, and it is here that the schema-first principle produces the framework's most original result. The mapped classes are themselves the desired-state declaration, so the developer does not hand-write the additive half of a migration at all: the engine reads every `@Table` class by classpath scanning, introspects the current database through the system catalogs, and emits the `CREATE TABLE`, `ADD COLUMN`, `ADD CONSTRAINT`, and `CREATE INDEX` statements needed to close the gap. Changes that cannot be inferred safely from a class — dropping a column, renaming a table, retyping a column, relaxing a constraint — are written explicitly as a list of ordered steps obtained from helper methods on the migration module (for example `sm4j.dropColumn(...)`, `sm4j.renameColumn(...)`, `sm4j.alterColumnSetType(...)`). The design principle is simple and, as far as the author is aware, not offered by any single existing Java tool: derive the changes that are always safe, and require the dangerous ones to be deliberate. The engine applies the additive and explicit steps in a fixed dependency-safe order, records each one in a history table so it is never applied twice, and runs the whole set inside one transaction guarded by a session advisory lock taken before the schema is read, so that concurrent application instances cannot interleave. PostgreSQL is the initial target dialect specifically because its DDL is transactional, so a failed migration is rolled back atomically and the database is never left in a half-changed state [14]. In the current build a migration is triggered from a small Java entry point; packaging this trigger as a command-line interface is planned (Chapter 5).

The third pillar is a two-layer query interface, whose design is inspired by the way the AWS DynamoDB SDK provides both a low-level document client and a higher-level interface so developers can pick the right tool per call. SDP4J's low-level layer wraps JDBC: it removes the repetitive parts (resource management, named instead of positional parameters, exception translation, automatic mapping of result sets to objects) but leaves SQL composition to the developer for full control. The high-level layer is a fluent, type-aware query builder for the common cases. Its naming and structure follow SQL closely, in the spirit of jOOQ [9] and TypeORM [15], so a developer who knows SQL recognises what each method does without having to learn new terminology.

### 1.4 Importance of Work

The importance of this work is partly practical and partly conceptual. On the practical side, there is real and recent demand in the industry for lighter Java persistence tools. Spring Data JDBC was introduced in 2018 by the Spring team explicitly as a simpler alternative to Spring Data JPA, with its lead developer publicly arguing that JPA's lazy loading and caching often "get in your way" and that for many applications a plain, immediate-execution model is better [16]. Micronaut Data, released the following year, made the same argument from a different angle by computing queries at compile time and avoiding runtime reflection entirely [17]. Newer projects in other ecosystems, such as Prisma in JavaScript and TypeScript, have also chosen the schema-first model and have grown quickly [18]. The trend across the industry is unmistakable: many teams are going back to basics on persistence because the heavyweight ORMs cost more than they save on small and medium projects. SDP4J contributes to this trend by combining the schema-first philosophy with annotation-driven mapping conventions familiar to Java developers, and by integrating migration management into the framework rather than treating it as a separate concern.

On the conceptual side, the work engages with a long-running design debate in software engineering. The object-relational impedance mismatch, which is the structural gap between how programs represent data and how databases represent data, has been treated for two decades primarily through one of two responses: build a more comprehensive ORM, or abandon objects entirely. SDP4J takes a less common middle path: accept the mismatch as real, expose it directly to the developer, and provide a thin and clear bridge across it instead of a thick layer that tries to hide it. The hypothesis being tested is that, for a developer who already knows Java and SQL, this kind of transparent bridge is more useful than additional abstraction.

Within that broad philosophy, the migration engine is the concrete point where this thesis claims an original contribution. The two established positions on schema management are well represented — fully manual versioned migrations (Flyway, Liquibase) and fully automatic schema derivation (Hibernate's auto-update) — and each has a known failure mode: the first is tedious and easy to drift from the code, the second is convenient but unsafe because it will attempt destructive changes without being asked. SDP4J's contribution is to show that the two need not be a binary choice: by deriving only the provably-safe additive changes and forcing destructive ones to be explicit, and by leaning on transactional DDL and an advisory lock for atomicity and concurrency, a framework can be both convenient and safe at once. The remaining two pillars are deliberately built from well-understood ideas; this one is where the schema-first stance pays off in a way the existing tools do not.

### 1.5 Expected Results

The expected outputs of this project are as follows. First, a working Java library, packaged for inclusion through Maven, that supports schema declaration through annotations, schema generation, ordered migrations, and the unified two-layer query interface against PostgreSQL. Second, a small set of example applications that demonstrate end-to-end usage of the framework and that serve as the basis for comparison against equivalent JDBC and Hibernate implementations of the same operations.

The expected qualitative outcome of the comparison is that SDP4J reduces persistence-related code volume substantially relative to raw JDBC, while keeping the SQL behaviour transparent and predictable in a way that Hibernate does not. The expected quantitative outcomes are bounded: SDP4J does not aim to outperform Hibernate on every benchmark or to match jOOQ on dialect coverage. Its target is small and medium projects, and its success is measured by how quickly a developer can go from an empty project to a working data layer with all three concerns (mappings, migrations, queries) covered, and by how readable and predictable the resulting code is. This comparison is realized in Chapter 4 as a structural one — code volume and the number of distinct concepts a developer must hold — rather than a runtime performance benchmark, which is identified as future work. The detailed methodology, the implementation, and the evaluation are reported in the later chapters of this document.

### 1.6 Structure of the Document

The remainder of this document is organised into the following chapters. Chapter 2, *Related Work*, surveys the existing tools and writings on Java persistence and on equivalent frameworks in other languages, and shows where SDP4J sits in this landscape and what it inherits, departs from, or contests. Chapter 3, *Methodology*, presents the theory behind the problem, the design constraints derived from it, the technology and platform choices, the system architecture, and the methodology behind each of the three pillars, together with the end-to-end solution flow and the validation approach. Chapter 4, *Implementation and Results*, describes the implementation in steps, quoting the key lines of the solution, and then reports the functional validation and the structural comparison against JDBC and Hibernate, analysing and commenting on the results. Chapter 5, *Conclusions*, draws together the achievements of the work and specifies the limitations and the future work that remains. The *Bibliography* lists all the sources cited throughout the document.

---

## 2. Related Work

This chapter reviews the work that SDP4J is built in conversation with. The sources are grouped into six themes: the heavyweight ORMs and the published critique of their complexity; the lighter Java persistence tools that handle one slice of the problem each; the recent industry shift back toward simpler persistence; the dedicated database migration tools; comparable frameworks from other programming-language ecosystems; and the principal counter-perspective. For each source the chapter explains briefly what it does, what problem it addresses, and why it matters for SDP4J.

### 2.1 Heavyweight ORMs and the Critique of Their Complexity

The dominant Java persistence tool is Hibernate, whose user guide and the book *Java Persistence with Hibernate* by Bauer, King, and Gregory together describe a framework that maps Java classes to database tables, manages a persistence context with automatic dirty checking, supports lazy loading through proxies, provides first and second level caches, and exposes its own query language called HQL [2], [19]. Hibernate is the reference implementation of Jakarta Persistence, the standard formerly known as JPA, whose 3.1 specification defines entities, the EntityManager, JPQL, the Criteria API, and lifecycle callbacks [20]. The framework is genuinely powerful and is well documented, but the volume of documentation is itself a sign of how much there is to learn before using it well. Mihalcea's *High-Performance Java Persistence* book is more than 450 pages and is necessary reading for anyone using Hibernate at scale, because the framework's defaults are not always the best choice and the developer needs to know how to tune them [3].

There is a substantial body of practitioner writing examining the costs of this approach. Neward's 2006 essay "The Vietnam of Computer Science" coined the most influential metaphor in the debate: ORM is a quagmire that starts well, gets more complicated as time passes, and traps its users in a commitment with no clear exit [5]. Atwood's blog post on the same theme amplified the argument and explicitly argued for the database-as-model approach over the object-graph-as-model approach [6]. Eder, the creator of jOOQ, has published a long series of articles arguing the same point from a different angle: ORMs train developers to think object-graph-first and imperatively, often hiding the declarative power of SQL; his "jOOQ vs. Hibernate: When to Choose Which" makes the practical case that schema-first projects are exactly where SQL-centric tools shine, and his "10 Common Mistakes Java Developers Make when Writing SQL" catalogues systematic problems that ORMs do not prevent [7], [8]. Mihalcea, despite being a Hibernate ORM committer, openly documents that `LazyInitializationException` is among the most common exceptions Hibernate users see and that the right fix is often to use a DTO projection rather than to keep loading the entity [4]. Each of these sources confirms a different facet of the same argument: Hibernate is not bad, but it is heavy, and that weight is often unjustified for small and medium projects.

### 2.2 Lighter Java Persistence Tools

Below the heavyweight ORMs, several Java tools handle one specific part of the persistence problem each. SDP4J is positioned against these tools not by competing with any one of them on its own ground, but by offering a single tool that covers all three needs (mappings, migrations, queries) at once for the project sizes it targets.

jOOQ, by Data Geekery, is the strongest Java tool for type-safe SQL [9]. It has two parts: a code generator that reads a live database schema and produces Java classes for tables, records, and routines, and a fluent SQL DSL whose interface hierarchy enforces SQL grammar at compile time. jOOQ does not hide SQL; it embraces SQL, and a query written in jOOQ reads almost exactly like the SQL it produces. The tool supports many dialects with consistent behaviour. Its limitation, from the perspective of a small or medium project that needs the full set of persistence concerns covered, is that it focuses on querying. It does not provide a migration system or an opinionated mapping layer, so a project using jOOQ usually combines it with Flyway and possibly with a thin mapping helper. SDP4J takes inspiration from jOOQ's fluent style for its high-level query layer.

MyBatis is another well-known Java persistence library [10]. It pairs hand-written SQL with Java mapper interfaces; the SQL is declared either in XML mapper files or in Java annotations, and MyBatis takes care of parameter binding and result-set mapping. The model is honest about SQL and avoids the surprises that come with full ORMs, but the XML configuration is a real source of friction in 2026, and the annotation form, while less verbose, ends up putting long SQL strings inside Java source files. Like jOOQ, MyBatis solves only one part of the problem and is usually combined with a separate migration tool.

Jdbi is a thin and deliberately minimal wrapper over JDBC [11]. Its own documentation puts its philosophy plainly: SQL is the native language of the database, and there is no need to wrap it, deconstruct it, or hide it. Jdbi exposes a fluent API for executing SQL, named parameter binding, and pluggable mappers, plus a declarative SQL Object extension where annotated interfaces become DAOs. Jdbi is a clean baseline for what a JDBC wrapper can look like, and SDP4J's low-level layer shares its general spirit, but Jdbi is by design only a JDBC wrapper and does not attempt mappings or migrations.

Two more Java tools are worth mentioning. Querydsl, by Mysema (now maintained by the community), provides type-safe query construction over JPA and SQL through generated Q-types and a fluent API; it pairs well with JPA but is not a complete persistence solution on its own [21]. Ebean is a JPA-compatible ORM that explicitly rejects JPA's session model and provides a session-less, immediate-save API, alongside built-in migration tooling and several lifecycle conveniences; it is a closer cousin to SDP4J's overall ambition than the others, although its design choice to remain JPA-annotation-compatible places it closer to the heavyweight end of the spectrum [22].

### 2.3 The Industry Shift Back to Simpler Persistence

Two recent industry projects confirm that the broader Java community has been moving back toward simpler persistence and provide direct precedent for SDP4J's design choices. Spring Data JDBC, introduced by the Spring team in 2018, is the clearest example [16]. Its lead developer, Jens Schauder, wrote on the Spring engineering blog that JPA's lazy loading and caching often "get in your way" and that for many applications it is better to have a model where loading and saving entities issues SQL immediately, with no session, no dirty tracking, no entity proxies, and one repository per aggregate root in the sense of Domain-Driven Design. Spring Data JDBC implements exactly this. It is not a port of JPA to JDBC; it is a deliberate simplification, and the fact that the Spring team built it inside their own ecosystem says clearly that the dominant heavyweight approach is not always the right one. SDP4J shares the immediate-execution philosophy and the principle of making SQL behaviour predictable.

Micronaut Data, released in 2019 by the Micronaut team, makes a related but architecturally different argument [17]. It computes queries ahead of time during compilation, generating the SQL or JPQL for repository methods at build time and eliminating runtime reflection and dynamic proxies. The benefits the team reports are concrete: dramatically smaller stack traces, lower memory usage, and full validation of repository signatures during compilation. Micronaut Data shows that compile-time data access is not just an academic idea but a working production approach. Its lesson for SDP4J is that schema metadata can be processed at build time rather than at runtime, although SDP4J does not currently aim for the same level of ahead-of-time compilation.

### 2.4 Database Migration Tools

Schema migration is a separate concern in most Java setups, handled by a dedicated tool, and the existing tools cluster at two ends of a spectrum that SDP4J's migration engine is designed to sit between. At the manual end is Flyway [12]. Flyway's model is the canonical versioned-migration model: each migration is a plain SQL or Java script with a filename like `V1__init.sql` or `V2__create_users.sql`, and applied migrations are tracked in a metadata table called `flyway_schema_history` that stores version, description, checksum, and timestamp. Migrations are applied in version order, exactly once each. Flyway's design philosophy, originally articulated by its creator Axel Fontaine, favours simplicity, plain SQL, and convention over configuration, and it deliberately rejects automatic down-migrations on the practical grounds that destructive changes cannot be reliably reversed. The cost of this safety is that the developer writes *every* change by hand, including the purely additive ones that simply restate what the entity classes already say. Liquibase [13] is more flexible but sits at the same manual end: schema changes are expressed as changesets inside a changelog file in XML, YAML, JSON, or formatted SQL, each with an id, an author, and a file, and many change types generate automatic inverse statements for rollback. That flexibility makes Liquibase powerful for large heterogeneous environments, but for small and medium projects it adds a significant amount of configuration and another file format to learn, and it too requires every change to be authored explicitly.

At the opposite, automatic end sits Hibernate's schema generation, whose `hbm2ddl.auto=update` mode derives schema changes by comparing the mapped entities against the database [2]. This removes the manual labour Flyway and Liquibase impose, but it is widely regarded as unsafe for production precisely because it derives *all* changes the same way: it will attempt structural alterations without the developer having asked for them, and it cannot be trusted with destructive operations. SDP4J's migration engine is designed to occupy the gap between these two positions. Like Hibernate it derives changes automatically, but only the additive ones that are always safe; like Flyway it records applied changes in a forward-only history table and requires destructive changes to be explicit and deliberate; and unlike either it pairs this with PostgreSQL's transactional DDL [14] and a pre-comparison advisory lock, so a failed migration is rolled back atomically by the database itself and concurrent migrators cannot interleave. The same forward-only, history-table discipline that Flyway pioneered is therefore preserved, but the tedious additive half of every migration is eliminated rather than hand-written.

### 2.5 Cross-Language Comparators

Several frameworks outside Java influence SDP4J's design and provide useful evidence that the schema-first model works in practice. Prisma, in JavaScript and TypeScript, is the clearest example [18]. It uses a single declarative file, `schema.prisma`, that describes the data source, generators, and models with attributes such as `@id` and `@relation`, and a CLI generates a fully type-safe client from this schema. The model solves the historic ORM trade-off between productivity and control by combining a single source of truth, an automated migration tool called Prisma Migrate, and a generated client that avoids both raw-SQL verbosity and classical-ORM over-abstraction. SDP4J borrows the philosophical commitment to a single source of truth, but expresses it through Java annotations on classes rather than through a separate schema file, because that is the convention that fits Java and avoids introducing yet another file format into a Java project.

TypeORM, also in TypeScript, is a decorator-driven ORM that supports both Active Record and Data Mapper styles within one library [15]. Entities are TypeScript classes annotated with decorators such as `@Entity` and `@Column`. The fluent query builder syntax of TypeORM directly inspires SDP4J's high-level query layer, particularly the way method chaining mirrors the structure of the SQL it produces. SQLAlchemy, in Python, is the most important architectural precedent for SDP4J's two-layer design [23]. SQLAlchemy splits explicitly into a Core layer (a SQL Expression Language with engines, connections, and table metadata) and an ORM layer (built on top of Core). The Core can stand alone for any database-enabled application, while the ORM adds productivity for projects that want it. Mike Bayer, the framework's creator, describes the design philosophy as "controlled automation, reduced boilerplate, succinct patterns of usage" rather than "do not make me understand things." This is exactly the philosophy SDP4J adopts: the low-level layer can stand alone for full control, and the high-level fluent layer adds productivity for the common cases.

GORM, in Go, illustrates how struct-tag-based mapping conventions and convention-over-configuration defaults can make a developer-friendly ORM with a small public API [24]. Its tag syntax is roughly equivalent to Java annotations and demonstrates that mapping metadata can be expressed concisely without needing a separate schema file or external code generation. GORM also confirms the trend towards simpler, more transparent persistence in modern language ecosystems, even as it remains a runtime-reflection-driven library.

---

## 3. Methodology

### 3.1 From problem to design constraints

Chapter 1 framed the object-relational impedance mismatch as a structural gap that the dominant tools answer in one of two ways: build a thicker abstraction that hides the relational model (Hibernate and the JPA family), or abandon objects and write SQL by hand against JDBC. SDP4J takes the position that the gap is real and worth crossing with a *thin and visible* bridge rather than a thick and opaque one. Turning that position into a buildable system requires translating it into concrete design constraints, and the methodology of this project is essentially the disciplined application of five such constraints.

The first constraint is that the relational schema is authoritative. Wherever a fact about the data can live either in the database or in the framework, it lives in the database, and the framework's job is to make that fact visible in Java rather than to invent a parallel truth. The practical consequence is that there is exactly one mapped class per table, and every other shape the application needs — a join projection, a summary row, a request body — is an ordinary Data Transfer Object that the framework is happy to populate but does not manage. In the vocabulary of enterprise patterns this is a commitment to **Data Mapper** over **Active Record**: the object is plain data, and all persistence behaviour lives in the framework around it rather than in methods on the object.

The second constraint is SQL transparency. A developer who knows SQL should be able to predict the statement that any SDP4J call will produce, and should never have to learn a second query language to express something SQL already expresses. This rules out a hidden query language in the spirit of HQL/JPQL, and it rules out "magic" method-name parsing. Where the framework offers a fluent builder, the builder's methods are named after the SQL clauses they emit, and where the builder would become awkward the developer can drop one level down and write the SQL directly.

The third constraint is immediate, predictable execution. SDP4J has no persistence context, no dirty checking, and no flush. A statement runs when the developer asks it to run and not before; reading an object never schedules a later write; and there is no proxy that can throw at an unexpected moment because a session has closed. This is the same philosophy that motivated Spring Data JDBC and Ebean's session-less model, and it is adopted here for the same reason: surprising write semantics are one of the largest hidden costs of the heavyweight ORM.

The fourth constraint is fail-fast validation at the boundary. Because the framework deliberately lets the developer write SQL fragments (WHERE clauses, JOIN conditions), it accepts the risk that those fragments contain a typo or reference a column that does not exist. The methodology answers this by validating every fragment against the known schema *before* it is sent to the database, so a misspelled column is rejected in Java with a precise message rather than surfacing as an opaque SQL error at runtime.

The fifth constraint is single-tool coverage. The three concerns that a small or medium project must solve — mapping, migration, and querying — are covered by one dependency with one mental model, so that adopting SDP4J does not turn into the familiar exercise of assembling a query builder, a migration tool, a pooling library, and a mapping helper and learning the seams between them.

### 3.2 Technology and platform choices

The framework is written in Java and built with Maven, packaged as a single jar with a small dependency surface. The build targets a modern Java language level (Java 25), and the code uses records for the immutable query and metadata model, switch expressions in the migration parser, and text blocks for the embedded catalog queries.

Three runtime dependencies were chosen, each filling exactly one role that would otherwise have to be reinvented. HikariCP provides connection pooling; it is the de-facto standard pool for the JVM and is fast and well understood, so SDP4J configures it with sensible defaults rather than writing its own pool. ClassGraph performs the classpath scan that discovers `@Table`-annotated classes for migrations; doing this well across class loaders and jar layouts is genuinely fiddly, and ClassGraph solves it. The PostgreSQL JDBC driver is the only database driver on the path, reflecting the deliberate single-dialect scope. JUnit is present as a test-scope dependency for future automated testing.

PostgreSQL is the initial and only target dialect, and the choice is methodological rather than incidental. PostgreSQL supports transactional DDL: `CREATE TABLE`, `ALTER TABLE`, `DROP`, and friends can all participate in a transaction and be rolled back. This is what makes the migration design safe without the framework having to implement its own compensation logic — if any statement in a migration batch fails, the database itself unwinds every preceding statement in the same transaction, and the schema is exactly as it was. PostgreSQL also exposes a rich, queryable set of system catalogs (`pg_tables`, `pg_indexes`, `pg_constraint`, and the SQL-standard `information_schema`), which is precisely the introspection surface the diff-based migration engine needs, and it offers session-level advisory locks, which the engine uses to make concurrent migrators safe.

### 3.3 System architecture

SDP4J is organized as a single client facade over three cooperating modules, plus a small core of shared utilities and a typed exception hierarchy. The client, `Sdp4jClient`, is an application of the **Facade** pattern: it is the only object an application constructs directly, it owns the `DataSource`, and it exposes the three modules through accessors, hiding their wiring behind one entry point. The pooling it configures by default, HikariCP, is itself an instance of the **Object Pool** pattern, reusing a bounded set of physical connections across many logical operations.

```
                         ┌────────────────────────┐
   application code ───► │      Sdp4jClient       │
                         │  (owns the DataSource) │
                         └───────┬──────┬─────┬────┘
                                 │      │     │
              getSm4j()  ────────┘      │     └──────── getSps4j()
                                 getSq4j()
        ┌──────────────┐   ┌──────────────────┐   ┌──────────────────┐
        │     SM4J     │   │       SQ4J        │   │      SPS4J        │
        │  migrations  │   │ high-level fluent │   │ low-level JDBC    │
        │  (schema)    │   │   query builder   │   │ named-param wrap  │
        └──────┬───────┘   └─────────┬─────────┘   └─────────┬────────┘
               │                     │                       │
               └─────────────────────┴───────────┬───────────┘
                                                  ▼
                                          HikariCP pool
                                                  ▼
                                            PostgreSQL
```

The three modules correspond directly to the three pillars of Chapter 1. **SM4J** (Schema Migration for Java) owns the annotation-to-DDL mapping and the migration engine. **SQ4J** (Simple Query for Java) is the high-level fluent layer — the type-aware builder for `SELECT`, `INSERT`, `UPDATE`, and `DELETE`. **SPS4J** (Simple Prepared Statement for Java) is the low-level layer — a thin named-parameter wrapper over a single JDBC `PreparedStatement` for cases where the developer wants full control of the SQL and of the connection. SQ4J and SPS4J together are the "two-layer query interface" the abstract describes; the layering deliberately echoes SQLAlchemy's Core/ORM split, where the lower layer is complete on its own and the higher layer adds convenience for the common cases.

The client can be constructed two ways, matching the two operational contexts. A connection-string constructor — `new Sdp4jClient(url, username, password, packageName)` — builds and configures a HikariCP pool internally with conservative defaults (a small idle minimum, a modest maximum pool size, and finite connection, idle, and leak-detection timeouts), which is the fast path for getting started. A `DataSource` constructor — `new Sdp4jClient(packageName, dataSource)` — hands control of connection management entirely to the application, which is the path for teams that already configure their own pool or that run inside a container-managed environment. In both cases the `packageName` argument tells the migration engine which package to scan for mapped classes.

### 3.4 The schema-first data model

A mapped class carries a `@Table` annotation at the type level and field-level annotations that name real SQL features. The annotation set is intentionally small and one-to-one with SQL: `@PrimaryKey`, `@NotNull`, `@ForeignKey` (carrying the referenced class, the referenced column, and an `OnDelete` action), `@Index`, `@UniqueKeysConstraint` (repeatable, for single- and multi-column uniqueness), `@Length` (the character length of a `VARCHAR` column), and a family of typed default annotations (`@DefaultInt`, `@DefaultBigInt`, `@DefaultReal`, `@DefaultDoublePrecision`, `@DefaultString`, `@DefaultTrue`, `@DefaultFalse`).

Column types are not annotated. They are derived from the Java field type by a fixed mapping: `String → VARCHAR(255)` by default, or `VARCHAR(n)` when the field carries `@Length(n)`; `Integer/int → INT`, `Long/long → BIGINT`, `Float/float → REAL`, `Double/double → DOUBLE PRECISION`, `BigDecimal → NUMERIC`, `Boolean/boolean → BOOLEAN`, `LocalDate → DATE`, `LocalDateTime` and `Instant → TIMESTAMP`, and `UUID → UUID`. Anything outside this set is rejected at parse time with a clear message rather than guessed at. The typed default annotations are checked against the inferred type, so `@DefaultInt` on a non-`INT` column, or `@DefaultString` on a non-`VARCHAR` column, is a parse-time error — defaults cannot silently disagree with the column they decorate. `@Length` is likewise only valid on a `String` field, and its value must be positive.

Naming is convention-driven and explicit. The table name comes from `@Table(name=...)` if given, otherwise from the class's simple name, lower-cased, or snake-cased when `mapToSnakeCase = true`. Column names follow the same rule from the field name. Generated constraint and index names are deterministic and human-readable — `fk_<table>_<column>` for foreign keys, `idx_<table>_<column>` for indexes, `uq_<table>_<columns>` for unique constraints — which matters because the migration engine later has to *find* these objects by name when a rename cascades to them.

The parser turns a class into an immutable `TableMetadata` holding a list of `ColumnMetadata`. This metadata model is the lingua franca of the whole framework: the migration module reads it to generate DDL, and the query module wraps it in an `EntityDescriptor` (adding a column-name-to-`Field` map) to drive validation and row mapping. There is, by design, a single parsing path, so the schema the migrator builds and the schema the query layer validates against can never drift apart.

### 3.5 Migration methodology

The migration engine is the most distinctive part of the design, and it works by separating two fundamentally different kinds of schema change.

**Additive changes are derived, not written.** Because the mapped classes *are* the desired end state, anything that needs to be *added* to reach that state can be computed. On each run the engine scans the configured package for `@Table` classes, introspects the live database for its current tables and columns through `pg_tables` and `information_schema.columns`, and computes the difference. Tables that exist as classes but not in the database become `CREATE TABLE`; columns present on a class but missing from an existing table become `ALTER TABLE … ADD COLUMN`; and foreign keys and indexes implied by the annotations are added if absent. This derivation is naturally idempotent — a class that already matches the database produces no statements — so re-running a migration is safe.

**Destructive and altering changes are declared explicitly.** Dropping a column, renaming a table or column, changing a column's type, setting or dropping a default, toggling `NOT NULL`, and dropping constraints cannot be inferred safely from a class (the class simply no longer mentions the thing), so the developer states them as an ordered list of steps obtained from `sm4j` helper methods. Each helper returns a `MigrationStepMetadata` record — a verb, its arguments, and the rendered DDL — and the human-readable action string it produces (for example `dropColumn(users, age)`) is exactly what the engine stores in history to guarantee once-only application.

The engine then **orders** the combined work in a dependency-safe sequence: create tables, add columns, apply the user's drop/modify steps, add foreign keys, add indexes. Foreign keys and indexes come last so that the tables and columns they reference already exist.

Critically, the entire operation — introspection, diff, and apply — runs under one connection inside a single transaction, and the engine acquires a PostgreSQL **session advisory lock** (`pg_advisory_xact_lock`) as the very first step, *before* it reads the database to compute the diff. This ordering is what makes concurrent migration safe: if two application instances start at once, the first to take the lock computes and applies its plan and commits, and only then does the second proceed — by which point its introspection sees the already-migrated schema and its diff is empty. Reading the database state under the same lock and transaction that will apply the changes removes the time-of-check-to-time-of-use gap entirely; combined with idempotent, `IF NOT EXISTS`-style additive DDL, a stale plan degrades to a no-op rather than a failure. On success the transaction commits and writes one history row per step; on any failure it rolls back — and because PostgreSQL DDL is transactional, the schema is left exactly as it was — and raises an `Sm4jException` whose message pinpoints the failing step by decoding the JDBC `BatchUpdateException` update counts.

Two safety rules deserve mention because they encode hard-won relational knowledge. First, the engine refuses to auto-add a `NOT NULL` column to an existing, possibly populated table unless that column also carries a default, because doing so would fail or silently corrupt existing rows; the developer is told to add a default or relax the constraint. Second, when a column rename is requested with the dependent-rename flag, the engine introspects `pg_constraint` and `pg_indexes` to find the index, foreign key, and unique constraints that mention the old column and renames them too, so the deterministic naming convention is preserved after the rename.

The very first run is a special case: when the history tables themselves are absent, the engine creates them, creates the entire schema implied by the classes, and records a single `initial_schema_migration()` step, establishing the baseline against which all later incremental runs diff.

### 3.6 Query methodology

The two query layers are designed to be picked per call, not per project.

**SPS4J — the low-level layer.** SPS4J is, in pattern terms, an **Adapter**: it adapts a clean named-parameter interface onto JDBC's positional `PreparedStatement`, and in doing so solves JDBC's two worst ergonomic problems while keeping the developer fully in charge of the SQL. The first problem is positional `?` parameters, which make any non-trivial statement hard to read and easy to mis-bind; SPS4J replaces them with named `:name` placeholders, parsing the SQL in a single pass to map each name to the positional indexes it occupies, so one `set(":id", value)` binds every occurrence of `:id`. The parser is literal-aware and cast-aware: text inside single or double quotes is left alone, and PostgreSQL's `::` cast operator is not mistaken for a parameter. The second problem is resource and exception handling; SPS4J translates every checked `SQLException` into an unchecked `Sps4jException`, and the staged builder (`connection(...)` then `sql(...)`) is a **Step Builder** — a Builder variant whose interface segregation makes it impossible at compile time to prepare a statement without first supplying a connection. Crucially, the developer owns the connection's lifecycle — closing an SPS4J handle closes only its statement, never the caller's connection — and the client provides a `closeResources(...)` helper for safe cleanup in a `finally` block. An `unwrap()` escape hatch returns the raw `PreparedStatement` for anything the wrapper does not cover.

**SQ4J — the high-level layer.** SQ4J is a fluent **Builder** whose method names mirror SQL: `select(...).from(Entity.class).innerJoin(...).on(...).where(...).orderBy(...).limit(...)`, plus `insertInto(...)`, `update(...)`, and `deleteFrom(...)`. As in SPS4J, the chain is realized as a sequence of single-method **Step Builder** interfaces, so the compiler guides the developer through the clauses in a sensible order. Every SQL fragment in the high-level layer — the `where(...)` clause and the join `on(...)` condition alike — uses the same named `:param` convention, bound with `.set(":param", value)`, so there is one binding style across the whole API and it matches the low-level SPS4J layer. The builder does not concatenate SQL directly; it accumulates state and, on a terminal call, produces an immutable query object (a `SelectQuery`, `InsertQuery`, `UpdateQuery`, or `DeleteQuery` record) — in effect a small abstract syntax tree (AST) for the statement, modelled as a **Value Object** using Java records. A dedicated renderer then walks that AST and produces the final SQL together with an ordered binding list inside a `RenderContext`. This separation of the representation from the operation that consumes it is in the spirit of the **Interpreter/Visitor** family, and it is what makes the builder both inspectable (`toQuery()` exposes the AST, and the renderer can produce a SQL preview without executing it) and safe (rendering is the only place SQL strings are assembled).

Validation happens before rendering. Column projections are checked in the builder: a qualified reference (`u.first_name`) must name a known qualifier and a real column on it; a bare reference must resolve to exactly one table in scope, and an ambiguous one is rejected with a message telling the developer to qualify it. WHERE and JOIN fragments pass through a `WhereClauseValidator` that scans the fragment, distinguishes identifiers from reserved keywords, function calls, string literals, and casts, and validates every column and qualifier it finds against a `FromScope` built from the entities in the statement. The validator also expands collection parameters into the right number of placeholders — binding a `List` to an `IN` parameter produces `(?, ?, ?)` and flattens the values — and enforces binding completeness, so a named WHERE clause with an unbound `:param`, or a bound `:param` that never appears in the SQL, is a precise Java-side error rather than a runtime SQL failure.

Execution and mapping are deliberately plain. A `QueryExecutor` borrows a pooled connection, binds the ordered values with `setObject`, runs the statement, and closes everything via try-with-resources. Rows are turned into objects by a `RowMapper`, which is a **Strategy**: `EntityRowMapper` and `DtoRowMapper` are the two concrete strategies, and `pickRowMapper` is a small **Factory** that selects between them by testing for `@Table`. The entity mapper matches result-set column labels to entity fields through the cached descriptor and sets them reflectively, while the DTO mapper matches columns to a DTO's fields by their snake-cased names, leaving unmatched DTO fields null and silently ignoring result columns that have no corresponding field — exactly the cheap, forgiving DTO behavior the design calls for. At the architectural level this is the **Data Mapper** pattern: the mapped class has no knowledge of persistence, in deliberate contrast to the Active Record style, so loading and saving never live as methods on the object itself. The two metadata caches (`EntityMetadataCache`, `DtoMetadataCache`) memoize each class's descriptor so the reflection cost is paid once per type rather than once per query.

### 3.7 End-to-end solution flow

The developer's workflow ties the modules together in a predictable arc.

```
  1. Model            write @Table-annotated classes (one per table)
        │             types inferred; constraints/defaults annotated
        ▼
  2. Configure        new Sdp4jClient(url, user, pass, "com.app.model")
        │             (or pass a custom DataSource)
        ▼
  3. Migrate          (a) declare destructive/altering steps as a List
        │             (b) sm4j.executeMigration(steps)
        │                 ├─ advisory lock + open one transaction  ◄─ first
        │                 ├─ scan @Table classes  ──┐
        │                 ├─ introspect live DB   ──┤ diff
        │                 ├─ derive additive DDL  ◄─┘
        │                 ├─ order: create→addCol→user steps→FK→index
        │                 └─ commit + record history  (rollback on fail)
        ▼
  4. Query            high level:  sq4j.select(...).from(...)...mapTo(...)
        │             low level:   client.getSps4j().connection(c).sql(...)
        ▼
  5. Map              entity (has @Table) or DTO (anything else)
```

The arc reinforces the single-tool claim: the same annotated classes that define the schema in step 1 drive the migration in step 3 and the query validation and mapping in steps 4–5, with no separate schema file, no code-generation step, and no second metadata source to keep in sync.

### 3.8 Data acquisition and handling

The framework works with two distinct kinds of data, obtained two different ways. *Schema metadata* is obtained by reflection over the mapped classes — ClassGraph discovers them, and the `MetadataParser` reads their annotations and field types — and by live introspection of the database through PostgreSQL's catalogs and `information_schema`. These two views are compared to drive migration. *Application data* — the actual rows — flows only through JDBC: into the database via bound `PreparedStatement` parameters (never string concatenation, which is the design's standing answer to SQL injection), and out of it via `ResultSet` reads that the mappers convert to objects by field type. Keeping these two data paths cleanly separated is what lets the framework be confident about the schema while remaining completely uninvolved in the semantics of the data itself.

### 3.9 Validation methodology

Because the project's success criteria are ergonomic rather than numerical — how little code, how few concepts, how predictable the result — the evaluation is built around two complementary methods, both reported in Chapter 4. The first is *functional validation through executable demonstration suites*: a set of runnable programs that exercise every public capability of each layer, including the deliberately-rejected error cases, so that the behavior described in this methodology can be observed rather than merely asserted. The second is *structural comparison*: implementing the same representative operations in raw JDBC, in Hibernate/JPA, and in SDP4J, and comparing them on code volume and on the number of distinct concepts each requires. Runtime performance benchmarking is explicitly out of scope for this iteration and is identified as future work; the design targets developer effort and predictability, and the evaluation is scoped to match.

---

## 4. Implementation and Results

### 4.1 Project structure and build

The implementation is a single Maven module of roughly 5,300 lines of Java across about 70 source files, organized by responsibility: `core` (the client, the `CommonUtil` helpers, and the exception hierarchy), `sm4j` (annotations, metadata, DDL generators, the parser, and the `SM4J` engine), `sq4j` (builders, step interfaces, query internals, renderers, validations, mappers, and metadata caches), `sps4j` (the named-parameter wrapper and its staged steps), and `demo` (the runnable validation suites and the example `User`/`Role` model). The build declares HikariCP, the PostgreSQL driver, and ClassGraph as runtime dependencies and JUnit as test-scope. The sections below walk through the implementation in the order a developer meets it, quoting only the lines that carry the design.

### 4.2 The client

`Sdp4jClient` is the composition root and the **Facade** for the whole library. Its two constructors realize the two configuration paths from Section 3.3, and the connection-string path applies the conservative pool defaults:

```java
HikariConfig config = new HikariConfig();
config.setJdbcUrl(url); config.setUsername(username); config.setPassword(password);
config.setMinimumIdle(5); config.setMaximumPoolSize(15);
config.setConnectionTimeout(5000); config.setIdleTimeout(300000);
config.setMaxLifetime(1800000); config.setLeakDetectionThreshold(60000);
return new HikariDataSource(config);
```

The client wires the modules (`new SM4J(dataSource, packageName)`, `new SQ4J(dataSource)`) and exposes them through `getSm4j()`, `getSq4j()`, and `getSps4j()`. It also owns the resource-closing helper used by the low-level layer, which closes a result set, any statements, and a connection in safe order, swallowing secondary close failures so one failure never leaks the rest:

```java
public void closeResources(ResultSet rs, Connection con, SPS4J... statements) {
    closeQuietly(rs);
    if (statements != null) for (SPS4J s : statements) closeQuietly(s);
    closeQuietly(con);
}
```

### 4.3 Annotation mapping

The annotations are deliberately declarative — most carry no members at all (`@PrimaryKey`, `@NotNull`, `@Index`), `@ForeignKey` carries `mapsTo`, `referencedColumn` (defaulting to `id`), and an `OnDelete` action, `@Length` carries a single `int`, and `@UniqueKeysConstraint` is `@Repeatable` so a class can declare several. `OnDelete` renders itself to SQL, with `SET_NULL` and `NO_ACTION` overriding the default `name()` rendering to insert the needed space.

`MetadataParser.parse` is the single entry point that turns a class into a `TableMetadata`. The field-level pass shows the design's discipline — type is resolved first (taking `@Length` into account for strings), then annotations refine the column:

```java
columnMetadata.setName(table.isSnakeCase() ? toSnakeCase(field.getName()) : field.getName());
columnMetadata.setType(resolveColumnType(field));     // String → VARCHAR(@Length ?: 255); BigDecimal → NUMERIC; …
if (field.getAnnotation(PrimaryKey.class) != null) { setPrimaryKey(true); setNullable(false); }
if (field.getAnnotation(NotNull.class) != null) { setNullable(false); }
setDefaultValue(clazz, field, columnMetadata);        // typed default, checked against the resolved type
setForeignKeyMetadata(field, columnMetadata);         // validates the referenced class is @Table
```

The type resolver is the fixed Java-to-SQL table from Section 3.4 and throws on any unmapped type; for `String` it reads `@Length` if present and otherwise falls back to 255, and `BigDecimal` resolves to `NUMERIC`. `setDefaultValue` enforces that each typed default matches its column's SQL type — and because a `VARCHAR` may now carry a length other than 255, the `@DefaultString` check matches on the `VARCHAR(` prefix rather than the exact literal, so `@Length` and `@DefaultString` compose. `setForeignKeyMetadata` rejects a foreign key whose target class is not itself `@Table`, resolving the referenced table name through the same naming rules. The resulting `ColumnMetadata` and `TableMetadata` are plain carriers; `MigrationStepMetadata` is a record whose `getAction()` produces the canonical history string.

### 4.4 DDL generation

DDL is produced by a small family of generators sharing a `CommonDdlsGenerator` base that renders a single column (`name type [NOT NULL] [DEFAULT …]`) and owns the deterministic naming helpers (`fk_…`, `idx_…`, `uq_…`). `CreateDdlsGenerator` assembles a `CREATE TABLE IF NOT EXISTS` from the columns, the primary key (throwing if a table declares none — a primary key is mandatory), and any table-level unique constraints, but deliberately *omits* foreign keys and indexes from the create statement. `AddDdlsGenerator` emits those separately as `ALTER TABLE … ADD CONSTRAINT fk_… FOREIGN KEY … REFERENCES …` and `CREATE INDEX IF NOT EXISTS idx_…`. Splitting table creation from foreign-key and index creation is what lets the engine order a whole multi-table migration safely: every table exists before any cross-table reference is added. `ModifyDdlsGenerator` and `DropDdlsGenerator` produce the explicit alter/drop/rename statements behind the `sm4j` helper methods.

### 4.5 The migration engine

`SM4J.executeMigration` is the core algorithm and follows the flow from Section 3.5 closely. The whole operation runs on one connection, in one transaction, under the advisory lock taken as the first action:

```java
try (Connection con = dataSource.getConnection()) {
    con.setAutoCommit(false);
    try {
        acquireMigrationLock(con);                 // pg_advisory_xact_lock — BEFORE any read
        if (!existsMigrationInDb(con)) { applyInitialSchema(con); con.commit(); return; }
        // … introspect, diff, order, apply, record history — all on `con` …
        con.commit();
    } catch (SQLException e) { con.rollback(); throw new Sm4jException(describeBatchFailure(...), e); }
}
```

Acquiring the transaction-scoped lock before introspection closes the time-of-check-to-time-of-use gap that a naive implementation would have: two instances starting together serialize on the lock, and the second one's introspection — run *after* the first has committed — sees the migrated schema, so its diff is empty. The initial path creates the `migrations` and `migration_steps` tables and their index, then for every class emits the create-table, foreign-key, and index DDL and records the single `initial_schema_migration()` step.

The incremental path is the diff. It filters out any explicitly-declared drop/modify steps already present in history (by their action string), parses the remaining destructive steps to learn which tables and columns are being dropped or renamed, introspects the columns of the tables it still needs to inspect, and then derives the additive work — taking renames and drops into account so a column that is being renamed is not also "re-added," and a dropped table is skipped entirely. The detection of genuinely new columns is the heart of it:

```java
return tableMetadata.getColumnMetadata().stream()
    .filter(col -> !existingDbColumnsNamesToNotBeDropped.contains(col.getName()))
    .toList();
```

The derived additive steps and the user's explicit steps are then concatenated in dependency order — create tables, add columns, user drop/modify steps, add foreign keys, add indexes — batched through one `Statement`, with history rows batched through one `PreparedStatement`. The `NOT NULL`-without-default guard is enforced as each add-column step is built, and the dependent-rename logic introspects `pg_constraint` and `pg_indexes` to carry index, foreign-key, and unique-constraint names along with a column rename. On failure the message names the failing step by decoding the `BatchUpdateException` update counts.

### 4.6 The low-level layer (SPS4J)

The named-parameter parser is the substance of SPS4J. In one pass it rewrites `:name` to `?`, records each name's positional indexes, and respects string literals and the `::` cast:

```java
if (c == ':') {
    if (next == ':') { rendered.append("::"); i++; continue; }          // cast, not a param
    if (Character.isJavaIdentifierStart(next)) {
        String name = namedSql.substring(i, j);                          // includes leading ':'
        indexes.computeIfAbsent(name, k -> new ArrayList<>()).add(parameterIndex++);
        rendered.append('?');
    }
}
```

Binding by name then drives every recorded index, so `set(":name", v)` fills all occurrences; binding by raw position, `setNull`, `addBatch`, the `execute*` family, and `unwrap()` round out the surface. The staged `InitStep`/`ConnectionStep`/`SqlStep` chain is the **Step Builder** that enforces `connection()`-before-`sql()` at compile time, and `close()` closes only the statement — the Adapter never assumes ownership of the caller's connection. The `Sps4jDemo` suite exercises all of this against a live database: fetching by named parameter, reusing one parameter in two positions with a single bind, an update returning a count, a batch insert, an explicit typed `NULL` bind, the `::` cast left untouched, and the `unwrap()` escape hatch setting a fetch size on the raw statement.

### 4.7 The high-level layer (SQ4J)

`SQ4J` is the entry point over a `QueryExecutor` and two metadata caches. The builders implement the **Step Builder** chain of single-method *step interfaces* (`SelectFromStep`, `SelectJoinStep`, `SelectOnStep`, `SelectWhereStep`, and so on), which is what gives the fluent **Builder** its guided, hard-to-misuse shape — at each point the developer can only call the methods that make sense next. A terminal call produces an immutable query record; `SelectQuery`, for instance, holds the projected fields, the from-table, the joins, the rendered WHERE and its bindings, the order-by, and the limit/offset. A renderer turns that record into SQL and an ordered binding list:

```java
ctx.append("SELECT "); if (q.distinct()) ctx.append("DISTINCT ");
renderProjectedFields(q.fields(), ctx);
ctx.append(" FROM "); renderTable(q.from(), ctx); renderJoins(q.joins(), ctx);
if (isValidString(q.whereSql())) { ctx.append(" WHERE ").append(q.whereSql());
    for (Object b : q.whereBindings()) ctx.addBinding(b); }
```

Every WHERE and ON fragment across the four statement types uses the same named `:param` convention bound with `.set(":param", value)`, so `select`, `update`, and `deleteFrom` read identically and a developer never has to remember which one wanted positional markers. Projection validation in `SelectBuilder` rejects an unknown qualifier, an unknown column, and an ambiguous bare column (with a message suggesting the qualified form). The `WhereClauseValidator` performs the fragment-level validation, collection expansion, and binding-completeness checks described in Section 3.6, uniformly for every fragment. Mapping is reflective and driven by the descriptor: `EntityRowMapper` matches result columns to entity fields and `DtoRowMapper` matches them to DTO fields by snake-cased name, with `pickRowMapper` choosing between them by testing for `@Table`. The `QueryExecutor` is a textbook try-with-resources JDBC loop for `fetch`, `executeUpdate`, and `executeBatch`.

### 4.8 Validation and results

Validation was carried out through five executable demonstration suites in the `demo` package, run against a live PostgreSQL instance. They were chosen to cover not only the success paths but the framework's fail-fast guarantees, since the rejection behavior is as much a feature as the happy path.

The `QueryDemo` suite is the most thorough, with 44 cases spanning the entire `SELECT` surface: projections (full, subset, single column, `*`, `DISTINCT`); the WHERE grammar (equality, `AND`/`OR`, parenthesized groups, `LIKE`, `IN` with collection expansion, `IS NULL`/`IS NOT NULL`, `NOT`, qualified columns); ordering (single, multiple, `ASC`/`DESC`); paging (`limit`, `limit`+`offset`); the four join types with and without aliases; mapping to entities, to a single `Optional`, and to DTOs across a join; and inspection via `toQuery()` and SQL preview via the renderer. Critically, eight of the cases assert *rejection*: an unknown column in the projection, an unknown column or qualifier in WHERE, a mismatched binding (a declared `:param` left unbound), and an ambiguous bare column across a join are all caught in Java with a precise message before any SQL is sent. The `InsertDemo`, `UpdateDemo`, and `DeleteDemo` suites do the same for the write paths — full and partial entities, primary-key filtering on update, batch insert, alias support, and rejection of null entities, empty batches, and unknown columns — and the `Sps4jDemo` suite covers the low-level layer end to end.

The qualitative result is that the system behaves exactly as the methodology specifies: schema is generated and migrated from the annotated classes, valid queries render to the expected SQL, and malformed queries fail early and legibly. The headline ergonomic claim is best shown by the structural comparison the methodology calls for. Consider one ordinary operation — *fetch the active users named "Alice," ordered by last name* — across the three approaches.

In **raw JDBC**, the developer writes roughly fifteen lines: acquire a connection, prepare a statement with positional `?` markers, bind each parameter by index, execute, then hand-walk the `ResultSet`, reading each column by name and setting each field on a new object, all inside a try-with-resources or a `finally` that must close three resources in the right order. Every one of those steps is a place to leak a connection, transpose a parameter index, or mismap a column.

In **SDP4J**, the same operation is one fluent expression whose shape is its SQL:

```java
List<User> users = sq4j.select("*").from(User.class)
    .where("is_active = :active AND first_name = :name")
    .set(":active", true).set(":name", "Alice")
    .orderBy("last_name ASC")
    .mapTo(User.class);
```

There is no connection to manage, no result-set loop, no manual column-to-field mapping, and a typo in `is_active` or `first_name` is rejected before execution. The reduction relative to JDBC is large and is concentrated exactly where JDBC's accident-proneness lives — resource handling and manual mapping.

In **Hibernate/JPA**, the line count for this single query is comparable to SDP4J's, and that is precisely the point the comparison is meant to surface. The cost of Hibernate is not lines on this query; it is the standing conceptual overhead the developer must carry to use those lines safely — the persistence context and entity lifecycle states, lazy-loading proxies and the `LazyInitializationException` they produce, dirty checking and flush timing, and the first- and second-level caches. SDP4J asks the developer to know Java and SQL and nothing else: there is no session, reading never triggers a write, and there is no proxy that can fail later. The structural comparison therefore lands where Chapter 1 predicted — *substantially less code than JDBC, and substantially less conceptual surface than Hibernate* — with the schema-first model covering mapping, migration, and querying in one tool.

One honest qualification of the present evaluation must be recorded. The demonstration suites are runnable assertions of behavior rather than an automated JUnit corpus; the `junit` dependency is declared but the automated suite is not yet written, so the validation is reproducible but manual. In the same spirit, no runtime performance benchmarking (latency or throughput against JDBC, Hibernate, or jOOQ) has been conducted; the claims in this chapter are structural and ergonomic, consistent with the project's stated success criteria, and performance measurement is deferred to future work.

### 4.9 Discussion

Taken together, the results support the chapter's central design bet. The diff-based migration engine removes the most tedious half of schema management (writing additive DDL) entirely, while keeping the genuinely risky half (destructive change) explicit and recorded — and PostgreSQL's transactional DDL, combined with the lock-first, single-transaction execution, makes the whole operation atomic and safe under concurrency without the framework simulating rollback itself. The two query layers let a developer stay high-level for the common cases and drop one level when a statement needs hand-shaping, without leaving the framework or learning a new vocabulary, and the single named-parameter convention now runs uniformly across both layers. And the fail-fast validation converts a whole class of runtime SQL errors into immediate, well-located Java errors, which is the concrete mechanism by which "transparent" becomes "safe" rather than merely "exposed." Where the design knowingly trades away breadth — a single dialect, and no cross-call transaction object — those are scoped, visible trade-offs rather than hidden complexity, and each is revisited in Chapter 5.

---

## 5. Conclusions

### 5.1 Achievements

This thesis set out to test a specific hypothesis: that for a developer who already knows Java and SQL, a thin and visible bridge across the object-relational gap is more useful, on small and medium projects, than a thick abstraction that hides the relational model. The work produced a complete, working framework — SDP4J — that embodies that bridge and lets the hypothesis be examined against a real artifact rather than an argument.

Concretely, the project delivered a single-dependency Java library, organized around a client facade and three modules, that covers all three persistence concerns a small project must solve. The schema-first mapping layer turns annotated classes into PostgreSQL schema with a small annotation vocabulary that names real SQL features and infers column types from Java types, with `@Length` and `BigDecimal` support giving precise control over `VARCHAR` sizing and exact-precision numerics. The migration engine contributes the design's most original idea: deriving additive schema changes automatically by diffing the mapped classes against the live database, while requiring destructive changes to be explicit and recorded, and executing the whole thing atomically and concurrency-safely on top of PostgreSQL's transactional DDL with a lock-first advisory lock and a history table for idempotency. The two-layer query interface provides a low-level named-parameter wrapper that removes JDBC's boilerplate without hiding its SQL, and a high-level fluent builder that mirrors SQL clause-for-clause, uses one uniform named-parameter convention throughout, validates every column and binding against the known schema before execution, and maps results to either managed-free entities or cheap DTOs. The functional demonstration suites confirm that all of this behaves as specified, including the deliberate rejections, and the structural comparison shows the predicted outcome — far less code than raw JDBC, and a far smaller standing conceptual load than Hibernate.

In short, the central claim of Chapter 1 — *if you know Java and SQL and you dislike unnecessary complexity, you already know how to use it* — is realized in the built system. The framework introduces no third large concept on top of Java and SQL; its annotations are SQL features, its query methods are SQL clauses, and its execution model is "the statement runs when you run it."

### 5.2 Limitations

The achievements are bounded in ways worth stating plainly. The framework targets a single dialect, PostgreSQL, and depends on PostgreSQL-specific facilities — transactional DDL, advisory locks, and the system catalogs — so it is not portable to other databases without real work. The query layer executes each call on its own pooled connection, so there is no object yet for grouping several statements into one application-level transaction. The migration system is forward-only by deliberate choice, like Flyway, so it offers no automatic down-migrations. The mapping convention treats every declared field of a mapped class as a persisted column, which keeps the model simple but means there is no notion of a transient field. The planned command-line tool is not yet built; migrations are currently triggered from a Java entry point. And validation to date is functional and structural; there is no automated test corpus and no runtime performance benchmark, so the framework's claims rest on observed behavior and code-structure comparison rather than measured latency. These are scoped, deliberate boundaries rather than accidental gaps, and each maps onto a clear item of future work.

### 5.3 Future work

The limitations map cleanly onto a future-work agenda, and most items are extensions rather than redesigns, which is itself evidence that the architecture is sound. The most immediate is the **command-line tool** that the design anticipates: wrapping the existing migration entry point so migrations can be run locally and in deployment pipelines without an embedded Java `main`. Close behind is an **automated test suite** — converting the demonstration suites into JUnit tests against an ephemeral PostgreSQL instance using a tool such as Testcontainers — and a **performance benchmark** comparing SDP4J with raw JDBC, Hibernate, and jOOQ on equivalent operations, which would turn the structural comparison of Chapter 4 into a measured one.

Beyond hardening, three capability extensions are natural. An explicit **transaction handle** would let several SQ4J calls share one connection and commit or roll back together, closing the one real gap between SDP4J and the session-based tools on the write path, while keeping the no-dirty-checking philosophy. **Broader type and precision coverage** — configurable `NUMERIC` precision and scale, timezone-aware timestamps, arrays, and JSON — would widen the range of schemas the framework can express. And looking further out, the migration engine's reliance on PostgreSQL-specific catalogs suggests a **pluggable dialect layer** as the path to a second database, while the precedent of Micronaut Data suggests that some of the reflection-driven work — metadata parsing and validation — could be moved to **compile-time annotation processing** for faster startup and earlier error detection, without changing the framework's surface or its schema-first philosophy.

None of these directions requires abandoning the thesis's core position. They extend a thin, visible bridge; they do not thicken it. That the natural next steps are additive, and that each preserves the "you already know how to use it" promise, is the clearest sign that the middle path between JDBC and the heavyweight ORM — accept the impedance mismatch, expose it, and cross it cleanly — was worth taking.

---

## Bibliography

[1] M. Tyson, "What is JDBC? Introduction to Java Database Connectivity," InfoWorld, 2021. [Online]. Available: https://www.infoworld.com/article/2260118/what-is-jdbc-introduction-to-java-database-connectivity.html (Accessed: April 2026).

[2] G. King, *Hibernate ORM 6.6 User Guide*, Hibernate Project, 2024. [Online]. Available: https://docs.hibernate.org/orm/6.6/userguide/html_single/ (Accessed: April 2026).

[3] V. Mihalcea, *High-Performance Java Persistence*, Self-published, 2016. [Online]. Available: https://vladmihalcea.com/books/high-performance-java-persistence/ (Accessed: April 2026).

[4] V. Mihalcea, "The best way to handle the LazyInitializationException," vladmihalcea.com, 2021. [Online]. Available: https://vladmihalcea.com/the-best-way-to-handle-the-lazyinitializationexception/ (Accessed: April 2026).

[5] T. Neward, "The Vietnam of Computer Science," Neward & Associates blog, 2006. [Online]. Available: https://blogs.newardassociates.com/blog/2006/the-vietnam-of-computer-science.html (Accessed: April 2026).

[6] J. Atwood, "Object-Relational Mapping is the Vietnam of Computer Science," Coding Horror, 2006. [Online]. Available: https://blog.codinghorror.com/object-relational-mapping-is-the-vietnam-of-computer-science/ (Accessed: April 2026).

[7] L. Eder, "jOOQ vs. Hibernate: When to Choose Which," Java, SQL and jOOQ Blog, 2015. [Online]. Available: https://blog.jooq.org/jooq-vs-hibernate-when-to-choose-which/ (Accessed: April 2026).

[8] L. Eder, "10 Common Mistakes Java Developers Make when Writing SQL," Java, SQL and jOOQ Blog, 2013. [Online]. Available: https://blog.jooq.org/10-common-mistakes-java-developers-make-when-writing-sql/ (Accessed: April 2026).

[9] Data Geekery GmbH, *jOOQ User Manual*, 2024. [Online]. Available: https://www.jooq.org/learn/ (Accessed: April 2026).

[10] MyBatis Project, *MyBatis 3 Reference Documentation*, 2024. [Online]. Available: https://mybatis.org/mybatis-3/ (Accessed: April 2026).

[11] Jdbi Contributors, *Jdbi 3 Developer Guide*, 2024. [Online]. Available: https://jdbi.org/ (Accessed: April 2026).

[12] Redgate, "Flyway Concepts: Versioned Migrations," 2024. [Online]. Available: https://documentation.red-gate.com/fd/versioned-migrations-273973333.html (Accessed: April 2026).

[13] Liquibase Inc., *Liquibase Documentation*, 2024. [Online]. Available: https://docs.liquibase.com/ (Accessed: April 2026).

[14] PostgreSQL Global Development Group, "Transactional DDL in PostgreSQL: A Competitive Analysis," PostgreSQL Wiki, 2024. [Online]. Available: https://wiki.postgresql.org/wiki/Transactional_DDL_in_PostgreSQL (Accessed: April 2026).

[15] TypeORM, *TypeORM Documentation*, 2025. [Online]. Available: https://typeorm.io/ (Accessed: April 2026).

[16] J. Schauder, "Introducing Spring Data JDBC," Spring Engineering Blog, Sep. 17, 2018. [Online]. Available: https://spring.io/blog/2018/09/17/introducing-spring-data-jdbc/ (Accessed: April 2026).

[17] G. Long, "Announcing Micronaut Data," Micronaut Framework Blog, Jul. 18, 2019. [Online]. Available: https://micronaut.io/2019/07/18/announcing-micronaut-data/ (Accessed: April 2026).

[18] Prisma, "What is Prisma ORM? (Overview)," Prisma Documentation, 2026. [Online]. Available: https://www.prisma.io/docs/orm (Accessed: April 2026).

[19] C. Bauer, G. King, and G. Gregory, *Java Persistence with Hibernate*, 2nd ed. Shelter Island, NY, USA: Manning Publications, 2015.

[20] Eclipse Foundation, "Jakarta Persistence 3.1 Specification," 2022. [Online]. Available: https://jakarta.ee/specifications/persistence/3.1/ (Accessed: April 2026).

[21] Querydsl Contributors, *Querydsl Reference Guide*, 2024. [Online]. Available: http://querydsl.com/ (Accessed: April 2026).

[22] R. Bygrave, *Ebean ORM Documentation*, 2024. [Online]. Available: https://ebean.io/docs/ (Accessed: April 2026).

[23] M. Bayer, "SQLAlchemy 2.0.0 Released," SQLAlchemy Blog, Jan. 26, 2023. [Online]. Available: https://www.sqlalchemy.org/blog/2023/01/26/sqlalchemy-2.0.0-released/ (Accessed: April 2026).

[24] GORM, *GORM Guides*, 2025. [Online]. Available: https://gorm.io/docs/ (Accessed: April 2026).
