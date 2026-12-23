# API Overview & Debugging Notes

> Portfolio documentation of the endpoints I was responsible for in **while ai thinks**.

## 1. Like API

### `POST /api/posts/{post_id}/like`
Toggle the current user's like state on a post.

- **Auth:** Required
- **Success (`200 OK`):**
```json
{
  "post_id": 42,
  "liked": true,
  "like_count": 15
}
```
- **Error cases:** `401 Unauthorized`, `404 Not Found` (post does not exist)

## 2. Report API

### `POST /api/posts/{post_id}/report`
Submit a moderation report for a post.

- **Auth:** Required
- **Request body:**
```json
{
  "reason": "spam",
  "details": "Repeated promotional links."
}
```
- **Success (`201 Created`):**
```json
{
  "report_id": 108,
  "post_id": 42,
  "status": "pending"
}
```
- **Error cases:** `400 Bad Request` (missing/invalid reason), `401 Unauthorized`, `404 Not Found`, `409 Conflict` (duplicate open report by the same user)

## 3. Registration Debugging Summary

| Issue Type | Symptom | Fix Summary |
| --- | --- | --- |
| Validation mismatch | Invalid/duplicate inputs returned vague server errors | Standardized field validation and returned clear `400`/`409` JSON error responses |
| Edge-case handling | Empty/whitespace values bypassed basic client checks | Enforced server-side trimming and uniqueness checks before insert |
| Error feedback | Frontend could not distinguish failure causes | Aligned API error schema so UI displays accurate user-facing messages |
