# Overview

This page describes steps to rotate the supabase JWT secret and some of the supabase passwords.

# New secrets

Generate a new JWT secret and regenerate JWT tokens based on the secret: 
```sh
JWT_SECRET="`openssl rand -base64 64 | tr -d '\n'`"

SERVICE_ROLE_KEY=`jwt encode --alg HS256 --secret "$JWT_SECRET" --iss supabase --exp=1840879945 --payload role=service_role`
ANON_KEY=`jwt encode --alg HS256 --secret "$JWT_SECRET" --iss supabase --exp=1840879945 --payload role=anon`

# bin/jwt-create is in the myenergy-db repo and the simt-supabase repo
PUBLIC_BACKEND_KEY=`bin/jwt-create jwt.secret.txt 1000 `uuidgen` public_backend`
FLOWS_ROLE_KEY=`bin/jwt-create jwt.secret.txt 1000 `uuidgen` flows`
```

Rotate a couple of the passwords too:
```sh
SUPABASE_ADMIN_PASSWORD=new_password
AUTHENTICATOR_PASSWORD=new_password
```

# Update the database passwords
```sql
ALTER USER supabase_admin WITH PASSWORD 'new_password';
ALTER USER authenticator WITH PASSWORD 'new_password';
```  

# Redeploy apps with new secrets

'refresh secrets' means run `fly secret set` for he secrets:
 
- fly-auth
  - refresh secrets: GOTRUE_JWT_SECRET
- fly-studio
  - refresh secrets: SUPABASE_ADMIN_PASSWORD SERVICE_ROLE_KEY JWT_SECRET
- fly-rest
   - refresh secrets: PGRST_DB_URI PGRST_JWT_SECRET
- fly-kong
   - refresh secrets: SUPABASE_SERVICE_KEY SUPABASE_ANON_KEY
- simt-scheduler
   - fly -c simt_scheduler/fly.toml secrets set SUPABASE_ANON_KEY=<new anon key>
   - fly -c simt_scheduler/fly.toml secrets set FLOWS_ROLE_KEY=<flows role jwt>

# Mediators

Edit the emlite.env and edit SUPABASE_ANON_KEY and SUPABASE_ACCESS_KEY (flows role key).

# Misc others

- Dbeaver connection
- .pgpass
- grafana data source
