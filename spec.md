# Specification

## Summary
**Goal:** Fix backend payload size errors, authorization issues, and image storage model for the WoodworkbyTanishas application.

**Planned changes:**
- Rewrite `listProducts` in `backend/main.mo` to accept `offset: Nat` and `limit: Nat` parameters and return `{ products: [Product]; total: Nat }`, removing the unbounded variant that caused IC0504 payload size errors
- Update the `Product` type in `backend/main.mo` to store `imageUrl: Text` instead of raw image bytes or base64 blobs; update `addProduct` and `updateProduct` accordingly
- Remove the admin-only guard from `getAnalyticsSummary`, replacing it with a non-anonymous caller check
- Simplify authorization on `addProduct`, `updateProduct`, and `deleteProduct` to allow any non-anonymous caller, removing role-based and `isAdmin` checks
- Update `frontend/src/hooks/useQueries.ts` to call the paginated `listProducts(offset, limit)` endpoint exclusively, supporting the Load More append pattern
- Update `frontend/src/components/AdminProductsSection.tsx` to use paginated fetching with a Load More button, 15-second timeout, and graceful error/retry state
- Update `frontend/src/pages/Collection.tsx` to use paginated fetching with a Load More button
- Update `ProductCard.tsx`, `ImageGallery.tsx`, and `ProductDetail.tsx` to render images using `imageUrl` string directly as `<img src>`, with a placeholder for empty strings

**User-visible outcome:** The product listing pages and admin section load correctly without payload size errors, images display via URL references, and authenticated users can manage products and view analytics without permission errors.
