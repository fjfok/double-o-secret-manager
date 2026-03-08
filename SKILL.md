---
name: double-o-secret-manager
description: Securely manages and retrieves secrets from a Double-O vault. Use for fetching API keys, loading environment variables, and caching secrets with the `oo` Python library.
license: MIT
metadata:
  author: Manus
  version: 1.0.0
  tags: ["secrets", "security", "api-keys", "double-o"]
---

# Double-O Secret Manager

This skill provides tools and guidance for securely managing secrets using the Double-O service and the `oo` Python library.

## Core Capabilities

- **Fetch Secrets**: Retrieve secrets securely using a short-lived token.
- **Load Environment**: Load secrets from a vault directly into environment variables.
- **Secret Caching**: Cache secrets in memory with a configurable Time-To-Live (TTL) to reduce API calls.

## Instructions

### 1. Install the `double-o` library

Before using this skill, ensure the `double-o` Python library is installed. You can also install optional dependencies for asynchronous operations and automatic retries.

```bash
# Standard installation
sudo pip3 install double-o

# With async and retry support
sudo pip3 install "double-o[all]"
```

### 2. Fetching a Single Secret

To retrieve a secret, use the `oo.get_secret()` function with a valid Double-O token. This is the most direct way to get a secret value into your script.

```python
import oo

# Your Double-O token
TOKEN = "YOUR_DOUBLE_O_TOKEN"

try:
    # Fetch the secret
    api_key = oo.get_secret(TOKEN)
    print("Secret fetched successfully.")
    # Now you can use the api_key in your application
except oo.AuthenticationError:
    print("Authentication failed. Please check your token.")
except oo.SecretError as e:
    print(f"An error occurred while fetching the secret: {e}")
```

### 3. Loading Secrets into Environment Variables

For applications that expect secrets in environment variables (like many popular libraries), you can use `oo.load_env()` to populate `os.environ` from a virtual .env vault.

```python
import oo
import os

# Your Double-O token for the virtual .env
TOKEN = "YOUR_VIRTUAL_ENV_TOKEN"

try:
    oo.load_env(TOKEN)
    print("Environment variables loaded successfully.")

    # Access secrets as environment variables
    openai_api_key = os.environ.get("OPENAI_API_KEY")
    if openai_api_key:
        print("OpenAI API key is ready to use.")
    else:
        print("OPENAI_API_KEY not found in the vault.")
except oo.EnvError as e:
    print(f"Failed to load environment variables: {e}")
```

### 4. Caching Secrets

To improve performance and reduce the number of API calls, you can cache secrets in memory for a specified duration (TTL in seconds). The `get_secret` function will return the cached value for subsequent calls until the TTL expires.

```python
import oo
import time

TOKEN = "YOUR_DOUBLE_O_TOKEN"

# Fetch and cache the secret for 5 minutes (300 seconds)
print("Fetching secret for the first time...")
secret1 = oo.get_secret(TOKEN, cache_ttl=300)
print("Secret cached.")

# This call will return the cached value without making an API call
print("Fetching secret for the second time...")
secret2 = oo.get_secret(TOKEN, cache_ttl=300)
print("Fetched from cache.")

# Manually invalidate the cache if needed
oo.invalidate_cache(TOKEN)
print("Cache invalidated.")
```

## Common Issues

- **`AuthenticationError`**: This usually means your token is invalid, expired, or does not have permission to access the requested secret. Verify your token in the Double-O dashboard.
- **`SecretError` / `EnvError`**: These errors occur if the secret or vault cannot be found or if there is a network issue. Check your token and ensure the Double-O service is accessible.
- **Installation Issues**: If you have trouble installing the library, ensure you are using a compatible Python version (>=3.8) and that `pip` is up to date.
