#### Fetch errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_BUNDLE_FETCH_ERROR` | The fetch API call failed. Potential causes include network errors or misconfigured bundle paths. |

#### Bundle errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_BUNDLE_MALFORMED` | The bundle is invalid JSON. |
| `ERR_WEBCAT_BUNDLE_MISSING_ENROLLMENT` | The bundle is missing the enrollment object. |
| `ERR_WEBCAT_BUNDLE_MISSING_MANIFEST` | The bundle is missing the manifest object. |
| `ERR_WEBCAT_BUNDLE_MISSING_SIGNATURES` | The bundle is missing its signatures. |

#### Enrollment errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_ENROLLMENT_TYPE_INVALID` | The enrollment is not of one of the supported enrollment types. |
| `ERR_WEBCAT_ENROLLMENT_MISMATCH` | The enrollment object does not match its published hash. |
| `ERR_WEBCAT_ENROLLMENT_POLICY_MALFORMED` | The policy on the enrollment does not match the expected format. Sigsum-specific. |
| `ERR_WEBCAT_ENROLLMENT_POLICY_LENGTH` | The policy on the enrollment is either empty or too long. Sigsum-specific. |
| `ERR_WEBCAT_ENROLLMENT_SIGNERS_MALFORMED` | The value of the signers property is not an array. Sigsum-specific. |
| `ERR_WEBCAT_ENROLLMENT_SIGNERS_EMPTY` | The signers array is empty. Sigsum-specific. |
| `ERR_WEBCAT_ENROLLMENT_SIGNERS_KEY_MALFORMED` | The signer keys are not in the expected format. Sigsum-specific. |
| `ERR_WEBCAT_ENROLLMENT_THRESHOLD_MALFORMED` | The signature threshold is not in the expected format. Sigsum-specific. |
| `ERR_WEBCAT_ENROLLMENT_THRESHOLD_IMPOSSIBLE` | The signers threshold is higher than the number of signers and, hence, unreachable. Sigsum-specific. |
| `ERR_WEBCAT_ENROLLMENT_LOGS_MALFORMED` | The logs are not in the expected format. Sigsum-specific. |
| `ERR_WEBCAT_ENROLLMENT_MAX_AGE_MALFORMED` | The enrollment max age is not in the expected format. |
| `ERR_WEBCAT_ENROLLMENT_TRUSTED_ROOT_MISSING` | The enrollment is missing the trusted_root property. Sigstore-specific. |
| `ERR_WEBCAT_ENROLLMENT_CLAIMS_MISSING` | The enrollment is missing the claims property. Sigstore-specific. |
| `ERR_WEBCAT_ENROLLMENT_CLAIMS_MALFORMED` | The enrollment claims are not in the expected format. Sigstore-specific. |
| `ERR_WEBCAT_ENROLLMENT_CLAIMS_EMPTY` | The enrollment claims array is empty. Sigstore-specific. |
| `ERR_WEBCAT_ENROLLMENT_SCHEMA_INVALID` | `enrollment_schema` is present but not a positive integer. |
| `ERR_WEBCAT_ENROLLMENT_SCHEMA_UNSUPPORTED` | `enrollment_schema` is newer than this extension supports; an update may be available. |
| `ERR_WEBCAT_ENROLLMENT_SCHEMA_DEPRECATED` | `enrollment_schema` is older than the configured minimum; the site must enroll again under a newer schema. |

#### Manifest errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_MANIFEST_VERSION_MISSING` | The manifest has no version. |
| `ERR_WEBCAT_MANIFEST_VERIFY_FAILED` | The manifest could not be verified against the signatures. |
| `ERR_WEBCAT_MANIFEST_THRESHOLD_UNSATISFIED` | The number of valid signatures did not satisfy the threshold specified on the enrollment. Sigsum-specific. |
| `ERR_WEBCAT_MANIFEST_MISSING_TIMESTAMP` | The timestamp property is missing from the manifest. Sigsum-specific. |
| `ERR_WEBCAT_MANIFEST_TIMESTAMP_VERIFY_FAILED` | The timestamp value could not be verified. Sigsum-specific. |
| `ERR_WEBCAT_MANIFEST_EXPIRED` | The manifest has expired. |
| `ERR_WEBCAT_MANIFEST_NOT_YET_VALID` | The manifest was signed in the future: the client clock is behind. |
| `ERR_WEBCAT_MANIFEST_FILES_MISSING` | No file list is present on the manifest, or the file list is empty. |
| `ERR_WEBCAT_MANIFEST_FILES_MALFORMED` | A file hash is not in the expected format: the unpadded base64url encoding of a SHA-256 digest. |
| `ERR_WEBCAT_MANIFEST_FALLBACK_HASHES_MALFORMED` | fallback_hashes is not a list of hashes in the same format as files. |
| `ERR_WEBCAT_MANIFEST_DEFAULT_CSP_MISSING` | No default CSP is present on the manifest. |
| `ERR_WEBCAT_MANIFEST_DEFAULT_CSP_INVALID` | The default CSP is invalid. See validateCSP. |
| `ERR_WEBCAT_MANIFEST_EXTRA_CSP_INVALID` | An extra CSP is invalid. See validateCSP. |
| `ERR_WEBCAT_MANIFEST_EXTRA_CSP_MALFORMED` | The extra CSP object is not in the expected format. |
| `ERR_WEBCAT_MANIFEST_WASM_MISSING` | No wasm property is present on the manifest. |
| `ERR_WEBCAT_MANIFEST_SCHEMA_INVALID` | `manifest_schema` is present but not a positive integer. |
| `ERR_WEBCAT_MANIFEST_SCHEMA_UNSUPPORTED` | `manifest_schema` is newer than this extension supports; an update may be available. |
| `ERR_WEBCAT_MANIFEST_SCHEMA_DEPRECATED` | `manifest_schema` is older than the configured minimum; the site must publish a manifest under a newer schema. |
| `ERR_WEBCAT_MANIFEST_PROVENANCE_MALFORMED` | `source` or `artifact` is present but not a string. |

#### CSP errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_CSP_MISMATCH` | The CSP returned by the server did not match any of the CSPs declared on the manifest. |

#### Headers errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_HEADERS_MISSING` | Response headers are unavailable for inspection. |
| `ERR_WEBCAT_HEADERS_LOCATION_EXTERNAL` | A redirection to an external origin was attempted via a location header. |
| `ERR_WEBCAT_HEADERS_LOCATION_SUBRESOURCE` | A subresource request was redirected via a location header. |
| `ERR_WEBCAT_HEADERS_FORBIDDEN` | The server returned a forbidden header. |
| `ERR_WEBCAT_HEADERS_DUPLICATE` | The server returned a duplicate critical header. |
| `ERR_WEBCAT_HEADERS_MISSING_CRITICAL` | A critical header was missing from the response. |
| `ERR_WEBCAT_HEADERS_ENROLLMENT_MALFORMED` | An enrollment header did not match the expected format. |

#### URL errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_URL_UNSUPPORTED` | A request was issued with an unsupported protocol or port. |

#### File errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_FILE_MISSING` | The file is not present on the manifest. |
| `ERR_WEBCAT_FILE_MISMATCH` | The file contents do not match the hash on the manifest. |

#### Baseline errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_BASELINE_DOWNGRADE` | The manifest version is lower than one already verified. |
| `ERR_WEBCAT_BASELINE_FORK` | A different manifest was already verified under the same version. |

#### Frame isolation errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_FRAME_ISOLATION_OAC_UNAVAILABLE` | The frame is not a member of an origin-keyed agent cluster. See https://developer.mozilla.org/en-US/docs/Web/API/Window/originAgentCluster |
| `ERR_WEBCAT_FRAME_ISOLATION_OAC_UNSUPPORTED` | The browser has no originAgentCluster getter at all: too old, or the feature is disabled. |

#### Internal errors

| Error code | Description |
| --- | --- |
| `ERR_WEBCAT_INTERNAL_UNEXPECTED` | WEBCAT threw while handling the request. A throw cancels the request either way; this code tells the user why. |

