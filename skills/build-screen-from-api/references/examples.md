# build-screen-from-api examples

## Output skeleton
- `features/orders/api/orders.types.ts`
- `features/orders/api/orders.service.ts`
- `features/orders/hooks/useOrdersQuery.ts`
- `features/orders/screens/OrdersScreen.tsx`
- `features/orders/components/OrderRow.tsx`

## State matrix template
- Loading: initial spinner/skeleton.
- Error: inline message + retry action.
- Empty: contextual empty state + next action.
- Success: list/detail content.

## Mapping pattern
Raw DTO -> domain model -> UI view model.
