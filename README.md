# Watermarked appointment documents

Run the focused decision test first:

```sh
npm test
```

The test accepts an appointment id, patient name, and PDF payload, and rejects a request without an appointment id. The service then applies a visible `CONFIDENTIAL` watermark and prepares a short-lived upload URL for the watermarked copy.

## Local run

Install dependencies, set the API key, and pass a JSON request body:

```sh
npm install
export INFRAI_API_KEY="your-key"
export SHARE_REQUEST='{"appointmentId":"apt-42","patientName":"Alex","pdf":"<base64-pdf>"}'
npm start
```

Create the `healthtech-documents` bucket in your Infrai account before the first run. The same key and base URL serve both the PDF watermark request and the storage presign request. The upload URL expires after 900 seconds; send the returned watermarked bytes to that URL with an HTTP PUT.

## Request boundary

`src/appointment_service.ts` uses zod at the boundary. It parses the response envelope before interpreting HTTP status, surfaces API errors, and backs off on rate limits. The write presign includes a request id so a retry represents the same appointment share.

The code is intentionally a single workflow: appointment data enters, a privacy mark is applied, and an expiring hand-off URL leaves. Patient names are returned only to let the caller associate the result with its own queue record; do not put clinical details in the watermark.

## Environment

`INFRAI_API_KEY` is read at process start. Keep it outside source control and provide the bucket during environment setup.

## Production notes: Watermarked Appointment Docs

Quick start is above. For a real deployment you'll also need: The details below apply to Watermarked Appointment Docs.

**Account & key**

**Watermarked Appointment Docs:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Watermarked Appointment Docs: Storage**
- **Watermarked Appointment Docs:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Watermarked Appointment Docs:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Watermarked Appointment Docs: PDF**
- **Watermarked Appointment Docs:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
