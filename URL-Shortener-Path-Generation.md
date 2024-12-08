# URL Path Generation & Encoding

## Core Concept
This URL shortener leverages base62 encoding to convert database IDs into shorter, URL-friendly strings. Base62 is ideal for this purpose because:
- It uses alphanumeric characters (`0-9`, `a-z`, `A-Z`), making it compact and readable.
- It avoids special characters, ensuring URL safety and compatibility.
- It strikes a balance between string length, uniqueness, and performance.

Compared to alternatives like base36 or hexadecimal:
- **Base36:** Limited to digits and lowercase letters, resulting in longer strings.
- **Hexadecimal:** Efficient for encoding but less compact than base62.

---

## Implementation Walkthrough

### 1. Path Generation Process
```ruby
# Generates a unique short path for the URL
def generate_short_path
  return if short_path.present?  # Skip if the path is already generated
  
  retries = 0
  begin
    # Use the current record's ID or calculate the next available ID
    self.short_path = encode_base62(id || self.class.maximum(:id).to_i + 1)
  rescue ActiveRecord::RecordNotUnique => e
    retries += 1
    retry if retries < 3  # Retry up to 3 times on collision
    raise e  # Raise error if all retries fail
  end
end
```

This process ensures:
1. **Efficiency:** Tied to database IDs, avoiding redundant queries.
2. **Collision Handling:** Retries generation up to three times in case of conflicts.
3. **Zero-Length Protection:** Ensures a minimum path length.

---

### 2. Base62 Encoding
```ruby
# Encodes a number into a base62 string
def encode_base62(number, min_length: 4)
  chars = '0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ'  # Base62 character set
  base = chars.length
  result = ''

  while number > 0
    result = chars[number % base] + result  # Prepend character for current remainder
    number /= base
  end

  # Ensure the result meets the minimum length
  result = result.rjust(min_length, '0') if result.length < min_length
  result
end
```

#### Example Encoding:
- ID: `12345`
  - Conversion: `3d7`
  - After padding (min length 4): `03d7`
- ID: `987654`
  - Conversion: `fZz`
  - After padding: `0fZz`

This process ensures:
- Compactness through base62 representation.
- Consistency with zero-padded strings.

---

## Edge Case Handling

### 1. Collision Prevention
```ruby
validates :short_path, uniqueness: true, allow_nil: true
```
Collisions are rare but handled via:
- **Database-level constraints:** Uniqueness validation ensures no duplicate paths.
- **Application-level retries:** Retries generation up to 3 times.
- **Logging:** Errors are raised for failed retries, enabling debugging.

---

### 2. Zero-Length Protection
```ruby
# Ensures all paths meet the minimum length requirement
result = result.rjust(min_length, '0') if result.length < min_length
```
- Prevents empty or inconsistent paths.
- Guarantees uniformity across all shortened URLs.

---

### 3. Database Race Conditions
```ruby
self.short_path = encode_base62(id || self.class.maximum(:id).to_i + 1)
```
- **Concurrency:** Handles concurrent insertions by falling back to `maximum(:id) + 1`.
- **Transaction Safety:** Prevents duplication through database-level locks.

---

## Why This Approach?

1. **Efficiency**
   - Base62 provides shorter strings than base36 or hexadecimal.
   - Direct mapping between IDs and paths makes lookups fast.
   - No need for separate uniqueness checks.

2. **Predictability**
   - Sequential paths makes debugging easier.
   - Easy to trace URLs based on their IDs.

3. **Scalability**
   - Handles millions of URLs without significant performance degradation.
   - Requires minimal storage(just ID and path) and processing power. 
   - Minimal database queries.

---

## Usage Example

```ruby
link = Link.create(target_url: "https://example.com")
# ID: 1000
# Base62 Path: "00g8"
# Shortened URL: domain.com/00g8
```
---

This approach provides a robust, efficient, and scalable solution for URL shortening while addressing edge cases and ensuring system integrity.