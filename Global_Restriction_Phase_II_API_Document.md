# Global Restriction Phase II — API Document

**Source:** Yang Ming Marine Transport Corp., *Global Restriction Phase II Software Design Specification*, version 1.1 (19 June 2025)  
**Document status:** Draft — implementation interface details require confirmation  
**Interface type covered:** Oracle database package integration described by the SDS. The SDS does not define HTTP/REST endpoints.

## 1. Purpose

This document describes the configured global-restriction checking capability in the SDS and the database interface information available from it. The feature adds configurable restriction rules for export bills of lading and invokes the new checking logic alongside the existing global restriction procedure.

The user has provided the new package/procedure name and its parameter list. Several parameter lengths and operational details are still unconfirmed and are marked **TBD** rather than inferred.

## 2. Interface overview

| Item | Definition |
|---|---|
| Interface style | Oracle PL/SQL package call; no REST API is specified |
| Existing integration point | `LT_GLOBAL_GENERAL_RESTRICT_PKG` |
| New package | `PKG_GLOBAL_RESTRICT_RULES_NEW` |
| New procedure/function | `PRC_RESTRICTION_CHECK` |
| Caller | Existing global-restriction processing flow; exact caller and invocation point TBD |
| Business scope | New configured restrictions; SDS says export Bill of Ladings |
| Rule setup storage | `T_LT_GR_RULE_GROUP`, `T_LT_GR_RULES`, `T_LT_GR_RULE_CRITERIA` |
| Rule outcome contract | TBD (including whether the caller receives a status, messages, or both) |

### 2.1 Conceptual processing flow

1. The existing global-restriction flow invokes its current checks.
2. `LT_GLOBAL_GENERAL_RESTRICT_PKG` is modified to invoke the new configured-restriction package.
3. The new package selects applicable criteria and rules based on the transaction context and configured effective dates/status.
4. It evaluates each rule against its configured object and conditions.
5. It returns or records the restriction result for the existing flow to handle. The exact result transport and handling are TBD.

Steps 3–5 describe the intended behavior at a functional level; the SDS does not define their executable contract.

## 3. Functional concepts

### Rule group

A rule group identifies a database object/view, an optional default condition, and the key column used to associate matching records with the transaction. The SDS describes user-maintained group code/name, object, default condition, key column, and remarks.

### Rule

A rule belongs to a rule group and contains a rule code/name, expression, user-facing message, optional effective-date configuration, allowed status, contact details, and remarks. The expression is evaluated against the selected rule-group object.

### Rule criteria

Criteria further restrict when a rule applies, including country, mode, value type/value, service loop, operator, trade, QC level, and online QC. The criteria setup also supports copying and loading setup data, but its API/load-file contract is not defined.

## 4. Data entities

The following tables are described in the SDS. This is a logical summary, not a final DDL or API schema.

### `T_LT_GR_RULE_GROUP`

| Column | Data type/length | Nullable | Remarks |
|---|---|---|---|
| `RG_GROUP_KEY` | `NUMBER` | No | Group key |
| `RG_GROUP_CODE` | `VARCHAR2(50 BYTE)` | No | Group code |
| `RG_GROUP_NAME` | `VARCHAR2(240 BYTE)` | No | Group name |
| `RG_OBJECT` | `VARCHAR2(240 BYTE)` | No | Rule object/view |
| `RG_DEFAULT_CONDITION` | `VARCHAR2(4000 BYTE)` | No | Default object condition |
| `RG_KEY_COLUMN` | `VARCHAR2(30 BYTE)` | No | Object key column |
| `RG_REMARKS` | `VARCHAR2(2000 BYTE)` | Yes | Remarks |
| `RG_CREATED_BY` | `VARCHAR2(30 BYTE)` | No | Created by |
| `RG_CREATED_ON` | `DATE` | No | Created on |
| `RG_MODIFIED_BY` | `VARCHAR2(30 BYTE)` | Yes | Modified by |
| `RG_MODIFIED_ON` | `DATE` | Yes | Modified on |
| `RG_FILTER_0`–`RG_FILTER_9` | `VARCHAR2(240 BYTE)` each | Yes | Filter fields |
| `RG_LOCK_KEY` | `NUMBER` | Yes | Lock key |

### `T_LT_GR_RULES`

| Field | SDS definition |
|---|---|
| `RULE_KEY` | Numeric primary key |
| `RULE_CODE`, `RULE_NAME` | Rule identifier and display name |
| `RULE_GROUP_KEY` | Foreign key to `T_LT_GR_RULE_GROUP.RG_GROUP_KEY` |
| `RULE_EXPRESSION` | Condition to evaluate |
| `RULE_MESSAGE` | Message associated with the restriction |
| `RULE_EFFECTIVE_DATE_TYPE` | `O` onboard date, `A` acceptance date, or `I` in date |
| `RULE_EFFECTIVE_FROM`, `RULE_EFFECTIVE_TO` | Optional effective-date range |
| `RULE_ALLOWED_STATUS` | Required; constraint listed as `Y`, `N`, or `W` |
| Contact/remarks fields | Optional contact person, email, and remarks |
| Audit/filter/lock fields | As described in the SDS |

### `T_LT_GR_RULE_CRITERIA`

| Field | SDS definition |
|---|---|
| `RC_KEY` | Numeric primary key |
| `RC_COUNTRY` | Optional country; SDS notes use `EU` for Europe |
| `RC_MODE` | Mode code |
| `RC_VALUE_TYPE` | Value type code |
| `RC_VALUES` | Criteria value |
| `RC_RULE_KEY` | Described as a foreign key to `T_LT_GR_RULES.RULE_KEY` |
| Service fields | Optional service loop, operator, and trade |
| QC fields | QC level and online QC |
| Audit/filter/lock fields | As described in the SDS |

## 5. Codes and allowed values stated in the SDS

| Attribute | Values |
|---|---|
| Rule mode (narrative) | Export, Import, FROB, Transshipment, Transit |
| Rule mode (`RC_MODE` table definition) | `E` Export, `I` Import, `F` FROB, `T` Transshipment, `S` Transit |
| Rule value type | Country, Port, Location, Terminal, Hub |
| Rule value type (`RC_VALUE_TYPE` table definition) | `C` Country, `P` Port, `L` Location, `T` Terminal, `H` Hub |
| QC level | `D` Documentation, `B` Booking, `O` Both |
| Online QC | `Y` before save; `N` batch QC |
| Rule allowed status | `Y`, `N`, `W` |
| Effective-date type | `O` Onboard Date, `A` Acceptance Date, `I` In Date |

The SDS includes a sample criterion using mode `Transport`, although `Transport` is not in the stated mode lists. Confirm whether it is valid and how it is encoded.

## 6. Proposed package contract — unresolved

The SDS establishes package-level integration intent, but does **not** specify an implementable procedure signature. Confirm and document at least:

| Contract element | Status |
|---|---|
| New package schema/owner | TBD |
| Procedure signature | `PKG_GLOBAL_RESTRICT_RULES_NEW.PRC_RESTRICTION_CHECK` |
| Input transaction identifiers and context (for example bill of lading, country, mode, service, operator, trade, QC stage) | Partially specified; see parameter table below |
| Input date used for effective-date selection | TBD |
| Input/export-only enforcement | TBD |
| Output format and how one or more restriction failures are conveyed | TBD |
| Whether results are returned, raised as exceptions, or persisted | TBD |
| Behavior when no criteria/rules match | TBD |
| Behavior for inactive, expired, or not-yet-effective rules | TBD |
| Ordering and short-circuit behavior when multiple rules fail | TBD |
| Commit/rollback ownership and transaction boundaries | TBD |
| Error codes/messages and logging | TBD |
| Authorization and execution grants | TBD |
| Timeout/performance expectations and bulk-call behavior | TBD |

### 6.1 Known procedure parameters

The following signature was provided for `PKG_GLOBAL_RESTRICT_RULES_NEW.PRC_RESTRICTION_CHECK`. Parameter descriptions, allowed values, nullability, and output semantics remain to be confirmed.

| Parameter | Direction | Oracle type | Description/status |
|---|---|---|---|
| `PI_REFERENCE` | IN | `VARCHAR2` (declared length not specified) | BL reference; user indicated no length limit; requiredness TBD |
| `PI_MODE` | IN | `VARCHAR2` (length TBD) | Codes provided: `E` Export, `ETSP` Export Transit, `F` FROB, `I` Import, `ITSP` Import Transit, `T2` Transport |
| `PI_QC_CHECK_FLAG` | IN | `VARCHAR2` (length TBD) | `Y` = Online QC before save/on submit; `N` = Batch QC after save |
| `PI_QC_LEVEL` | IN | `VARCHAR2` (length TBD) | `B` = Booking, `D` = Documentation, `O` = Both |
| `PI_TYPE` | IN | `NUMBER` | Currently unused; reserved for future selection of a particular QC type. Pass `NULL` for current calls. |
| `PI_VALUE` | IN | `VARCHAR2` (length TBD) | Pass `NULL` for current calls; intended for a value on which QC is checked when applicable in future. |
| `PO_ALLOWED_STATUS` | OUT | `VARCHAR2(1)` | `Y` = allowed and QC passed; `N` = not allowed / QC error |
| `PO_RESULT_STATUS` | OUT | `VARCHAR2(1)` | `Y` = passed; `N` = error |
| `PO_RESULT_TEXT` | OUT | `VARCHAR2(4000)` | QC error message |

No HTTP method, URL, authentication scheme, request headers, or JSON schema can be derived from this SDS.

## 7. Rule evaluation expectations from the SDS

- Rule groups supply the configured object, default condition, and object key column.
- Rules supply expressions and messages and are linked to a rule group.
- Criteria determine additional applicability by country/mode/value and optional service/operator/trade/QC fields.
- Effective dates, effective-date type, and allowed status are stored on rules.
- The new package is intended to check restrictions from the new setup and be called by the existing package.
- The SDS says 34 new restrictions are in scope for export Bill of Ladings. The sample rule list contains 40 rows, codes `3012`–`3051`; confirm the authoritative count and whether all rows are in scope.

The SDS does not define how null or omitted criteria are interpreted, whether multiple criteria combine with AND/OR, or how the default condition and rule expression are parenthesized/combined. These must be specified before treating this as a stable interface.

## 8. Validation, errors, and security

The setup UI is described as allowing users to build or enter conditions and validate them before saving. The validation operation's API, supported SQL expression grammar, failure response, and security controls are not specified.

Because configured expressions and object names affect database query execution, implementation should define and enforce an allowlist for objects/columns and a safe expression strategy. The SDS does not specify those controls. Do not treat free-form SQL validation alone as an execution-safety contract.

Runtime validation response, error taxonomy, user-facing messages, logging, and retry behavior: **TBD**.

## 9. Examples and compatibility

The SDS provides sample rule and criterion data, but no runtime request/response or PL/SQL call examples. A valid example cannot be written until the package signature and result contract are approved.

The existing `LT_GLOBAL_GENERAL_RESTRICT_PKG` is the integration point named by the SDS. Compatibility requirements for existing callers, failure propagation, and rollout/migration behavior are not defined. The SDS describes migration of existing restrictions as a later phase; this document covers only the new configured checks unless scope is expanded.

## 10. Source clarifications required

Resolve these SDS inconsistencies before finalizing table/API contracts:

1. **Restriction count:** narrative says 34; sample rules contain 40 rule codes (`3012`–`3051`).
2. **Criteria value type:** `RC_VALUES` is declared `NUMBER`, but examples use string values such as `CNTAO`.
3. **Online QC type:** `RC_ONLINE_QC` is declared `DATE`, but the documented values are `Y`/`N`.
4. **Rule foreign key type:** `RC_RULE_KEY` is declared `VARCHAR2(4000)`, while `RULE_KEY` is `NUMBER`.
5. **Rule mode:** sample data includes `Transport`, while documented mode values include `Transshipment` and `Transit`, not `Transport`.
6. **Required/default semantics:** several columns are marked `NOT NULL` despite descriptions/examples that imply optional values, including group default condition and criterion fields. Confirm actual requiredness.
7. **Condition evaluation semantics:** define criteria combination, null handling, default-condition composition, effective-date boundary behavior, and whether a matching expression means a restriction violation.
8. **Status meaning:** define the behavior represented by `Y`, `N`, and `W`.

## 11. Finalization checklist

- [ ] Confirm the API is an Oracle PL/SQL package interface (or provide the REST/service specification if one exists).
- [ ] Provide the new package and procedure/function signatures.
- [ ] Define inputs, outputs, errors, transaction behavior, and invocation timing.
- [ ] Approve the authoritative rule count and resolve the schema/code inconsistencies above.
- [ ] Define expression safety, permissions, and validation rules.
- [ ] Add executable PL/SQL usage examples and representative success/failure outcomes.
