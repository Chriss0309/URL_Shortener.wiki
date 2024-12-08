# Security Implementation

## Rate Limiting & Protection

The application utilizes the `rack-attack` gem to implement a robust and comprehensive request throttling system:

```ruby
class Rack::Attack
  # Configure the caching mechanism for rate limiting
  if ENV["REDIS_URL"]
    Rack::Attack.cache.store = ActiveSupport::Cache::RedisCacheStore.new(url: ENV["REDIS_URL"])
  else
    Rack::Attack.cache.store = ActiveSupport::Cache::MemoryStore.new
  end

  ### Request Throttling Rules ###

  # 1. Throttle URL creation requests
  throttle('links/create/ip', limit: 10, period: 1.minute) do |req|
    req.ip if req.path == '/links' && req.post?
  end

  # 2. Limit URL visit frequency
  throttle('links/visit/ip', limit: 60, period: 1.minute) do |req|
    req.ip if req.path =~ /^\/[A-Za-z0-9]{8}$/
  end

  # 3. Control access to analytics stats
  throttle('links/stats/ip', limit: 30, period: 1.minute) do |req|
    req.ip if req.path =~ /\/links\/\d+\/stats$/
  end

  # 4. Apply a global rate limit across all requests
  throttle('req/ip', limit: 300, period: 5.minutes) do |req|
    req.ip unless req.path.start_with?('/assets/')
  end

  # Block suspicious user agents
  blocklist('block_suspicious_uas') do |req|
    req.user_agent&.match?(/\b(curl|wget|scrapy|bot|spider)\b/i)
  end

  # Custom response for throttled requests
  self.throttled_responder = lambda do |env|
    [429, {}, ["Too many requests. Please try again later.\n"]]
  end
end
```

### Explanation of Rate Limits
- **URL Creation**: Limited to 10 requests per minute per IP address, preventing spamming of new short URLs.
- **URL Visits**: Capped at 60 visits per minute per IP, balancing regular usage with protection against abuse or DDoS attacks.
- **Analytics Access**: Restricted to 30 requests per minute per IP, safeguarding sensitive data from excessive access.
- **Global Limit**: Ensures no IP makes more than 300 requests in 5 minutes, providing a broader safety net against misuse.

---

## Safe Data Fetching

To fetch webpage titles securely, the application uses `Nokogiri` with careful handling of external URL requests:

```ruby
def fetch_title
  return if target_url.blank?

  begin
    require 'nokogiri'
    require 'open-uri'

    # Mimic browser-like behavior with headers
    user_agent = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'

    # Open the URL safely with timeouts and headers
    doc = Nokogiri::HTML(URI.open(
      target_url,
      'User-Agent' => user_agent,
      'Accept' => 'text/html,application/xhtml+xml',
      'Accept-Language' => 'en-US,en;q=0.5',
      read_timeout: 10,
      ssl_verify_mode: OpenSSL::SSL::VERIFY_PEER
    ))

    # Find the title tag and get its content
    title_tag = doc.at_css('title')
    self.title = title_tag.content.strip if title_tag
  rescue OpenURI::HTTPError, StandardError => e
    Rails.logger.error("Failed to fetch title: #{e.message}")
    nil
  end
end
```

### Key Security Measures
1. **Headers Configuration**: Adds headers like `User-Agent` and `Accept` to emulate real browser requests, reducing the likelihood of being flagged or blocked.
2. **Error Handling**: Catches and logs errors (e.g., HTTP exceptions or parsing failures) to ensure the application remains stable.
3. **Timeouts**: Sets read timeouts to avoid indefinite hangs on unresponsive URLs, protecting against denial-of-service attempts.
4. **SSL Verification**: Enforces SSL checks to guard against man-in-the-middle attacks and ensure connections are secure.

---

## Additional Protections

### 1. Human Verification
The system integrates human verification to ensure only legitimate users create short URLs:

```ruby
def create
  @link = Link.new(link_params)
  if verify_turnstile && @link.save
    redirect_to @link, notice: "Short URL created successfully!"
  else
    @link.errors.add(:base, "Please verify you are human")
    render :new, status: :unprocessable_entity
  end
end
```

This step helps filter out bots and automated submissions, adding a layer of defense against spam.

---

### 2. URL Validation
All URLs are validated to ensure they conform to proper formats before being processed:

```ruby
def show
  uri = URI.parse(@link.target_url)
  if uri.is_a?(URI::HTTP) || uri.is_a?(URI::HTTPS)
    render :show
  else
    redirect_to root_path, alert: "Invalid URL format"
  end
rescue URI::InvalidURIError
  redirect_to root_path, alert: "Invalid URL format"
end
```

### Key Features
- **Protocol Check**: Ensures URLs use `http` or `https` protocols only.
- **Error Handling**: Redirects users to a safe page with an appropriate error message if the URL is invalid.

---

## Summary of Protections

This security strategy effectively addresses a wide range of potential vulnerabilities:
- **Rate Limiting**: Protects the application from excessive or abusive requests.
- **Safe Data Handling**: Ensures that fetching webpage titles is secure and reliable.
- **Human Verification**: Reduces the risk of automated spam or bot attacks.
- **Validation**: Prevents malicious or malformed URLs from entering the system.
