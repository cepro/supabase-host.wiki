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

Rest the secrets for the variables listed below in each fly app (`fly secret set`):
 
- fly-auth
  - GOTRUE_JWT_SECRET
- fly-studio
  - SUPABASE_ADMIN_PASSWORD
  - SERVICE_ROLE_KEY 
  - JWT_SECRET
- fly-rest
   - PGRST_DB_URI
   - PGRST_JWT_SECRET
- fly-kong
   - SUPABASE_SERVICE_KEY
   - SUPABASE_ANON_KEY
- simt-scheduler
   - SUPABASE_ANON_KEY
   - FLOWS_ROLE_KEY

# Mediators

Edit the emlite.env and edit SUPABASE_ANON_KEY and SUPABASE_ACCESS_KEY (flows role key).

# Misc others

Depending on what passwords are changed you may also need to edit these:

- Dbeaver connection
- .pgpass
- grafana data source
