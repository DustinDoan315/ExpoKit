# flatlist performance checklist

- Stable `keyExtractor` based on persistent IDs.
- `renderItem` passes minimal, stable props.
- `onEndReached` guarded against duplicate triggers.
- Avoid oversized images inside rows.
- Confirm loading/footer components do not thrash layout.
