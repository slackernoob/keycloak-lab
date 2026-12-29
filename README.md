# Keycloak patching lab

Run Keycloak on your own computer, connect an app to it, then patch it from **26.4.7** to **26.6.4** without losing data. At the end, you roll the patch back.

No Keycloak experience needed.

> **For practice only.** This lab uses weak passwords, plain HTTP and Keycloak's development mode. Never use this setup for a real service.

## What you are running

| Part | What it does |
|---|---|
| **Keycloak** | A shared login page for many apps |
| **Postgres** | The database that stores Keycloak's users and settings |

The program and its data are separate. That is why you can replace Keycloak with a newer version and keep your users.

## Before you start

You need:

- Windows with [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- Port 8080 free on your computer

Download or clone this repository, open PowerShell in its folder, and check that Docker is running:

```powershell
docker version
```

You should see both a `Client` and a `Server` section. If `Server` is missing, open Docker Desktop and try again.

## Step 1: Start Keycloak

```powershell
docker compose up -d
```

This reads `docker-compose.yml`, downloads both programs and starts them. `-d` runs them in the background.

Wait about a minute, then check that Keycloak has started:

```powershell
docker compose logs keycloak | Select-String "started in"
```

You should see `Keycloak 26.4.7 ... started in ...`. If nothing appears, wait a little and try again.

Open http://localhost:8080/admin/ and log in with username `admin` and password `admin`. A warning about a temporary admin account is normal here.

## Step 2: Create a realm and a user

A **realm** is a separate space with its own users and apps. The built-in `master` realm is for managing Keycloak itself, so you create a new one.

**Create the realm**

1. Click **Manage realms**, then **Create realm**.
2. Set **Realm name** to `myrealm` and click **Create**.
3. Check that `myrealm` is now shown as the current realm.

**Create the user**

1. Click **Users**, then **Create new user**.
2. Set **Username** to `myuser`. Fill in a made-up email, first name and last name.
3. Click **Create**.
4. Open the **Credentials** tab and click **Set password**.
5. Enter a practice password, turn **Temporary** off, and save.

**Test it:** open http://localhost:8080/realms/myrealm/account and log in as `myuser`.

The `admin` account does not work here. It belongs to `master`, and each realm has its own list of users.

## Step 3: Connect a test app

An app that uses Keycloak for login is called a **client**. You will use Keycloak's own demo app.

**Tell Keycloak about the app**

1. In the [admin console](http://localhost:8080/admin/), make sure you are in `myrealm`.
2. Click **Clients**, then **Create client**.
3. Set **Client type** to `OpenID Connect` and **Client ID** to `myclient`. Click **Next**.
4. Leave **Client authentication** off and **Standard flow** on. Click **Next**.
5. Fill in these two fields and click **Save**:

| Field | Value | Why |
|---|---|---|
| **Valid redirect URIs** | `https://www.keycloak.org/app/*` | Where Keycloak may send people after login |
| **Web origins** | `https://www.keycloak.org` | Which website may call Keycloak from the browser |

**Tell the app about Keycloak**

1. Open https://www.keycloak.org/app/.
2. Set **Keycloak URL** to `http://localhost:8080`, **Realm** to `myrealm` and **Client** to `myclient`.
3. Click **Save**. A **Sign in** button should appear.

If your browser asks whether the site may access your local network, allow it. The app needs this to reach Keycloak on your computer.

## Step 4: Log in and look at a token

1. In the test app, click **Sign in** and log in as `myuser`. The app should greet you by name.

   If you are not asked for a password, you were still logged in from step 2. This is **single sign-on**.
2. In the admin console, go to **Clients** > **myclient** > **Client scopes** > **Evaluate**.
3. Under **Users**, choose `myuser`, then click **Generated access token**.

A **token** is the signed note Keycloak gives an app to say who you are. The app never sees your password. Some lines to look for:

| Line | Meaning |
|---|---|
| `iss` | Who issued the token |
| `preferred_username` | The username |
| `azp` | The app it was made for |
| `exp` | When it expires |

Anyone holding a real token may be able to act as that user, so treat tokens like passwords.

## Step 5: Patch Keycloak

On a real service, first read the [upgrade notes](https://www.keycloak.org/docs/latest/upgrading/) for every version you are passing through.

### 5.1 Record how things are now

List the users, so you can compare after the patch:

```powershell
docker compose exec postgres psql -U keycloak -d keycloak -c "SELECT r.name AS realm, u.username FROM user_entity u JOIN realm r ON r.id = u.realm_id;"
```

You should see `admin` in `master` and `myuser` in `myrealm`.

### 5.2 Change the version

In `docker-compose.yml`, make these changes and save:

1. Add `# ` in front of the `26.4.7` image line.
2. Remove the `# ` in front of the `26.6.4` image line.
3. Remove the `# ` in front of the `KC_HTTP_HOST` line.

The result should look like this. Only one `image` line may be active, and the spaces at the start of each line matter.

```yaml
    # image: quay.io/keycloak/keycloak:26.4.7
    image: quay.io/keycloak/keycloak:26.6.4
```

```yaml
      KC_HTTP_HOST: 0.0.0.0
```

`KC_HTTP_HOST` is needed because, from 26.6, development mode may only accept connections from inside its own container.

### 5.3 Download the new version

The old version keeps running while this downloads, which keeps the downtime short.

```powershell
docker compose pull keycloak
```

### 5.4 Stop Keycloak and back up

Downtime starts here. Stop Keycloak so that nothing changes during the backup. Postgres keeps running.

```powershell
docker compose stop keycloak
```

Create the backup inside the Postgres container. No output means it worked.

```powershell
docker compose exec postgres pg_dump -U keycloak -d keycloak -Fc -f /tmp/before-patch.dump
```

Check that the backup is readable. You should see three lines: `client`, `realm` and `user_entity`.

```powershell
docker compose exec -T postgres pg_restore --list /tmp/before-patch.dump | Select-String "TABLE DATA public (realm|client|user_entity) "
```

Copy it to your own folder:

```powershell
docker compose cp postgres:/tmp/before-patch.dump ./before-patch.dump
```

Check that it arrived. `Length` should be well above 0.

```powershell
Get-Item before-patch.dump
```

**Do not continue without a good backup.** It is your only way back.

### 5.5 Start the new version

```powershell
docker compose up -d
```

Docker replaces the Keycloak container. Keycloak then updates its database tables by itself.

> **If you also see `postgres-1 Recreated`:** this can happen, and your data is safe. It is stored in the `pgdata` volume, outside the container. You do not need to fix anything:
>
> 1. Continue to 5.6 and check that your users are still listed.
> 2. Keep the `before-patch.dump` file in your own folder. The copy inside the old Postgres container is gone, so this is now your only backup.
> 3. If any users are missing, stop and go to step 6 to restore the backup.
>
> Never run `docker compose down -v` to fix a problem here. The `-v` deletes the `pgdata` volume and all your data.

### 5.6 Check the result

Wait about a minute, then check the version. You should see `26.6.4`.

```powershell
docker compose logs keycloak | Select-String "started in"
```

Look for errors. No output is good.

```powershell
docker compose logs keycloak | Select-String "ERROR"
```

Then:

1. Run the command from 5.1 again. The users should be the same.
2. In the [test app](https://www.keycloak.org/app/), sign out, then sign in as `myuser`.

If both work, the patch is done and the downtime is over.

## Step 6: Roll back

Changing the version number back is not enough. The new version has changed the database, and the old version cannot use it. You need the old version **and** the backup.

Anything changed after the backup is lost.

**1. Stop Keycloak:**

```powershell
docker compose stop keycloak
```

**2. Undo your changes from 5.2** in `docker-compose.yml`, so that `26.4.7` is the active image line again. Save the file.

**3. Copy the backup into the Postgres container:**

```powershell
docker compose cp ./before-patch.dump postgres:/tmp/before-patch.dump
```

**4. Delete the upgraded database.** Only do this if the backup passed the checks in 5.4.

```powershell
docker compose exec postgres dropdb -U keycloak --force keycloak
```

**5. Create an empty database and restore the backup into it.** No output means it worked.

```powershell
docker compose exec postgres createdb -U keycloak keycloak
```

```powershell
docker compose exec postgres pg_restore -U keycloak -d keycloak --exit-on-error /tmp/before-patch.dump
```

**6. Start the old version:**

```powershell
docker compose up -d
```

**7. Check the result** as in 5.6. This time the version should be `26.4.7`.

## Notes

- All Keycloak state is in Postgres (the `pgdata` volume), so the Keycloak container can be replaced without losing users or config.
- Keycloak migrates the database schema the first time a new version starts. 26.4.7 can't use the migrated schema, so a rollback needs the dump taken before the upgrade.
- Keep a copy of the dump on the host. `docker compose up -d` may recreate the Postgres container, and anything in its `/tmp` is lost.
- Read the upgrade notes for every version between the current one and the target. The `KC_HTTP_HOST` change is listed under 26.6.0.
- Test an actual login after upgrading. A clean startup log isn't enough.

Not covered: HTTPS, clustering, custom providers, zero-downtime upgrades.

## Stop or clean up

Stop the lab and keep your data:

```powershell
docker compose stop
```

Start it again later:

```powershell
docker compose start
```

Remove the lab completely. `-v` also **deletes all its data**, including your realm and user.

```powershell
docker compose down -v
```

Your `before-patch.dump` file is not removed. Delete it yourself when you no longer need it.

## Common problems

| Problem | What to try |
|---|---|
| `port is already allocated` or `ports are not available` | Another container or program is using port 8080. Stop it, then run `docker compose up -d` again. |
| `Invalid parameter: redirect_uri` | Check **Valid redirect URIs** in `myclient`. |
| You return to the test app but are not logged in | Check **Web origins** in `myclient`, and allow the site to access your local network. |
| A `yaml` or `mapping key` error | Check that only one `image` line is active under `keycloak`, and that the spaces line up. |
| The page does not load after the patch | Check that the `KC_HTTP_HOST` line is active, then run `docker compose up -d` again. |
