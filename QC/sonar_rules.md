# Team conventions for Sonar recommendations

- Ansible plays and tasks keep "name" as the first key. Never suggest moving a module or any other key above "name".
- In YAML, quoting a plain string does not change its value. Do not claim quoting breaks `when:`, `that:` or `register:`.
- Only yes/no/on/off/true/false and numbers change type when unquoted.
- Placeholder values (containing FAKE, PLACEHOLDER, EXAMPLE, DUMMY, CHANGEME) are not real secrets.
- Password hashing fixes must use a random per-user salt (os.urandom), never a hard-coded salt.
- If the intended behaviour is unclear, do not guess; say a human must decide.
