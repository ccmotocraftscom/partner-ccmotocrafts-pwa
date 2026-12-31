# CC Motocrafts — Supabase Auth & Confirmation Email Setup Guide

## Why Confirmation Emails Sometimes Don't Arrive
Supabase's built-in default SMTP has strict hourly rate limits (~2-4 emails/hour) and emails can land in Gmail **Spam / Promotions** or be delayed.

## Recommended Production Setup (Zero Missed Logins)
1. **URL Configuration (REQUIRED)**
   - Supabase Dashboard -> **Authentication -> URL Configuration**
   - Set **Site URL**: `https://www.ccmotocrafts.in`
   - Add **Redirect URLs**:
     - `https://www.ccmotocrafts.in`
     - `https://manager.ccmotocrafts.in`
     - `https://partner.ccmotocrafts.in`

2. **Instant Manual Confirm for Verified Staff / Partners (Fastest & Safest)**
   - Supabase Dashboard -> **Authentication -> Users**
   - Find the staff/partner email -> click the user -> click **Confirm Email**
   - Keep **Confirm email = ON** globally so random unverified users cannot enter.

3. **Custom SMTP (Optional for Unlimited Automated Emails)**
   - Supabase Dashboard -> **Authentication -> SMTP Settings**
   - Connect Gmail App Password, Brevo, or Resend SMTP (`info@ccmotocrafts.in`) so confirmation & password reset emails arrive instantly in Inbox.

4. **When `Invalid login credentials` Happens**
   - Either the password does not match what was set when the account was first created, OR the email is still unconfirmed in Supabase -> **Authentication -> Users**.
   - Use **Forgot Password** (or reset password from Supabase Dashboard -> Users -> Send Password Recovery) instead of registering a duplicate account.
