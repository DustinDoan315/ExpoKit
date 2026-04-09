# auth navigation flow

- Keep auth stack separate from app stack/tabs.
- Avoid mixing protected and public screens in the same route group without guards.
- After logout, clear sensitive in-memory caches and reset to unauthenticated entry.
