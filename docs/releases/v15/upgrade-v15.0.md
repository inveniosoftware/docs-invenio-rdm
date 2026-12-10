# Upgrade from v14 to v15

<!-- TODO: complete with the general upgrade steps (packages, database, search mappings, ...). -->

!!! warning "Backup"

    Always backup your database, [statistics indices](../../operate/ops/backup_search_indices.md) and files before you try to perform an upgrade.

## Update your configuration or infrastructure

### Switch from reCAPTCHA to ALTCHA

[ALTCHA](../../operate/customize/captcha.md), a self-hosted captcha, replaces Google reCAPTCHA.

*Required for upgrade*: **only if you customized the templates or REST frontend listed in step 2.**

1. In `invenio.cfg` (and your environment variables or secrets), replace the reCAPTCHA keys:

    ```diff
    - RECAPTCHA_PUBLIC_KEY = "..."
    - RECAPTCHA_PRIVATE_KEY = "..."
    + ACCOUNTS_ALTCHA_ENABLED = True
    + ACCOUNTS_ALTCHA_HMAC_KEY = "CHANGE ME"
    ```

    In production, [`RATELIMIT_STORAGE_URI`](../../operate/customize/rate-limiting.md#use-a-shared-storage-in-production) must point to a shared storage such as Redis. If you skip this step but keep the reCAPTCHA keys, ALTCHA is enabled automatically.

2. If you overrode any of these, [update them](../../operate/customize/captcha.md#customized-templates), otherwise the forms are rejected:

    - `invenio_accounts`: `register_user.html`, `forgot_password.html`, `send_confirmation.html`
    - `invenio_oauthclient`: `signup.html`, `_macros.html`, `base.html`
    - a custom REST frontend for sign-up after an external login

3. Rebuild your assets (`invenio-cli assets build`) and restart your instance.

4. Test sign up, forgot password and resend confirmation, plus sign-up with ORCID if you use it.

5. Optional: remove `www.google.com` and `www.gstatic.com` from your Content Security Policy (`APP_DEFAULT_SECURE_HEADERS`) if you added them for reCAPTCHA.

<!-- TODO: add screenshot of the widget while it is verifying -->
