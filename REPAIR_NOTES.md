# ARIYAN GLORY source repair

## Repairs applied
- Added the missing `re` import used by the region-aware guest generator.
- Made guest-generator version lookup, User-Agent region/language, MajorRegister language,
  and subsequent UID/password login use the selected region (default IND).
- A guest account is not sent to login unless MajorRegister confirms registration.
- Removed plaintext password printing from the generator console.
- Kept the existing `accounts.json` list format (`uid`, `password`, plus optional metadata).
- Removed the incompatible optional `blackboxprotobuf` dependency from requirements;
  `ariyan_reg.py` already treats its decoder import as optional.
- Pinned protobuf to `>=7.35.1,<8`, matching the generated protobuf sources.
- Fixed `setup.sh` to launch the actual `main3.py` entry point present in this archive.

## Verification
Python source syntax and ZIP integrity were checked. Live service authentication, Android/Termux
runtime behavior, and actual in-game sessions were not verified.
