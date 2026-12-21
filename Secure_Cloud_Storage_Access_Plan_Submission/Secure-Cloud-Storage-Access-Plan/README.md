# Secure Cloud Storage and Access Plan

## Project Overview
This project presents a security plan for a cloud-based student-records application. It explains how student information and uploaded files should be classified, stored, accessed, encrypted, backed up, and recovered.

The design is cloud-provider-neutral and can be implemented using Amazon S3, Azure Blob Storage, or Google Cloud Storage.

## Objectives
- Classify student information by sensitivity.
- Design private cloud storage and consistent naming rules.
- Apply role-based, least-privilege access for students, teachers, and administrators.
- Protect data in transit and at rest.
- Define backup, retention, and recovery procedures.

## 1. Data Classification

| Data | Sensitivity | Protection |
|---|---|---|
| Student name, ID, class | Confidential | Role-based access; encryption |
| Contact details and address | Highly confidential | Restricted access; audit logs |
| Marks, grades, attendance | Highly confidential | Student/assigned teacher/admin access |
| Uploaded assignments | Confidential | Student owner and assigned teacher |
| Identity documents/certificates | Highly confidential | Restricted staff access; expiring links |
| Public course information | Public | Integrity controls; no personal data |

## 2. Storage Design and Naming Rules

Use a **private cloud storage bucket/container** with public access blocked.

```text
student-records-private/
├── profiles/{student_id}/
├── results/{academic_year}/{student_id}/
├── assignments/{class_id}/{student_id}/
├── certificates/{student_id}/
└── audit-exports/{year}/{month}/
```

Naming rules:
- Use internal student IDs rather than names in object paths.
- Use lowercase letters, numbers, hyphens, and underscores.
- Include academic year or date where useful.
- Never include passwords, access tokens, or sensitive personal details in filenames.
- Keep backups in a separate restricted location or account.

## 3. IAM and Least-Privilege Access

| Role | Permissions |
|---|---|
| Student | Read own profile, results, and assignments; upload own assignments; update permitted contact fields. Cannot access other students' records or manage IAM. |
| Teacher | Read records for assigned classes; add marks, attendance, and feedback for those classes. Cannot administer cloud storage or IAM. |
| Admin | Access records needed for approved duties; manage users, roles, retention, and recovery. Sensitive actions must be logged. |

Security rules:
- Authenticate users and authorise every request on the server.
- Check both the user's role and record ownership/class assignment.
- Require multi-factor authentication (MFA) for teachers and administrators.
- Use separate application service identities; never share root credentials.
- Use temporary, narrowly scoped download links that expire quickly.
- Review permissions regularly and remove access when roles change.

## 4. Encryption and Data Protection

**Encryption at rest:** Enable cloud-provider-managed encryption for stored files and backups. For highly sensitive records, consider customer-managed encryption keys and restrict key administration.

**Encryption in transit:** Require HTTPS/TLS for browser-to-application and application-to-storage communication. Do not allow insecure HTTP connections.

Additional safeguards include private storage, versioning, upload validation, malware scanning, and audit logs for sensitive reads and changes. Do not store secrets in source code.

## 5. Backup and Recovery Plan

- Enable object versioning to recover overwritten files.
- Create encrypted daily backups and retain them for 30 days as a starting policy, subject to institutional and legal requirements.
- Keep a separate backup copy in another account or region where feasible.
- Restrict backup deletion to a small authorised admin group.
- Test restoration at least quarterly and record the results.
- Suggested initial targets: Recovery Point Objective (RPO) of 24 hours and Recovery Time Objective (RTO) of 8 hours. Confirm these targets with the institution.

## 6. Architecture Diagram

![Secure student-records storage architecture](secure_storage_architecture.png)

## Conclusion

The proposed design keeps student records private by default, gives each role only the access required for its work, encrypts information during storage and transfer, and maintains protected backups. Server-side authorisation, audit logging, and regular restore tests help reduce unauthorised access and data loss.

## Author
**K Ajay**  
**Task:** Secure Storage and Access Plan  
**Domain:** Cloud Computing

## Star

If you like this repository please hit with a star!!
