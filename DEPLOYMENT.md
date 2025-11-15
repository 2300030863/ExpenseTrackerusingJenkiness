# Expense Tracker Deployment Guide

## Overview

This guide explains how to deploy the Expense Tracker application and resolve common deployment issues.

## Deployment Options

### Option 1: Docker Deployment (Recommended)

The project includes Docker Compose for easy deployment:

```bash
docker-compose up -d
```

This will:
- Build and start the MySQL database
- Build and start the Spring Boot backend on port 8086
- Build and start the React frontend with Nginx on port 80

The application will be accessible at: `http://localhost/expense-tracker/`

### Option 2: Tomcat Deployment

If you need to deploy to a Tomcat server, follow these steps:

#### 1. Build the Frontend

```bash
cd Frontend
npm ci
npm run build
```

This creates a `dist` folder with the production build configured for the `/expense-tracker/` base path.

#### 2. Deploy to Tomcat

Copy the built files to Tomcat's webapps directory:

```bash
mkdir -p /path/to/tomcat/webapps/expense-tracker
cp -r Frontend/dist/* /path/to/tomcat/webapps/expense-tracker/
```

#### 3. Configure Routing

Create `WEB-INF/web.xml` in the expense-tracker directory:

```bash
mkdir -p /path/to/tomcat/webapps/expense-tracker/WEB-INF
cp web.xml /path/to/tomcat/webapps/expense-tracker/WEB-INF/
```

This configuration ensures that all routes (like `/expense-tracker/login`, `/expense-tracker/dashboard`) are handled by the React app instead of returning 404 errors.

#### 4. Configure Backend API Proxy

Update Tomcat's configuration to proxy API requests to the Spring Boot backend.

Add to `conf/server.xml`:

```xml
<Host name="localhost" appBase="webapps">
    <Context path="/expense-tracker" docBase="expense-tracker" />
    
    <Valve className="org.apache.catalina.valves.rewrite.RewriteValve" />
</Host>
```

And create `conf/Catalina/localhost/expense-tracker.xml`:

```xml
<Context>
    <!-- Proxy API calls to backend -->
    <Parameter name="proxyPass" value="http://backend:8086"/>
</Context>
```

## Common Issues and Solutions

### Issue 1: 404 Error on Route Refresh

**Problem:** When accessing routes like `/expense-tracker/login` directly or refreshing the page, you get a 404 error.

**Solution:**
- For Docker deployments: The nginx.conf already includes the fix
- For Tomcat deployments: Ensure `WEB-INF/web.xml` is properly configured (see above)

### Issue 2: Recurring Transactions Not Showing

**Problem:** The recurring transactions list is empty or not displaying.

**Causes:**
1. **Empty state**: If no recurring transactions exist, the UI now shows a helpful empty state message
2. **API connection**: Check that the backend is running and accessible
3. **Authentication**: Ensure you're logged in and the token is valid

**Solution:**
- Check browser console for API errors
- Verify backend is running: `curl http://localhost:8086/expense-tracker-api`
- Check network tab in browser dev tools

### Issue 3: Transactions Not Showing

**Problem:** The transactions list is empty.

**Causes:**
1. **Empty state**: If no transactions exist, the UI now shows a helpful empty state message
2. **Filters**: Check if filters are hiding all transactions
3. **API connection**: Verify backend connectivity

**Solution:**
- Clear all filters
- Check the "Search transactions" field
- Verify API connectivity as above

### Issue 4: Assets Not Loading (CSS/JS files)

**Problem:** The app loads but styles are missing or broken.

**Solution:**
This is usually caused by incorrect base path configuration:

1. For Vite builds, ensure `vite.config.js` has:
   ```js
   base: '/expense-tracker/'
   ```

2. For Nginx, ensure the location block includes:
   ```nginx
   location /expense-tracker/ {
       alias /usr/share/nginx/html/;
   }
   ```

3. Rebuild and redeploy after making changes

## Jenkins CI/CD

The project includes a Jenkinsfile for automated builds and deployments.

### Using Docker Deployment

The default Jenkins pipeline:
1. Checks out code
2. Builds and tests the backend
3. Builds the frontend
4. Builds Docker images
5. Deploys to staging (on develop branch)
6. Deploys to production (on main branch)

### Using Tomcat Deployment

To deploy to Tomcat via Jenkins:

1. Uncomment the "Deploy to Tomcat" stage in the Jenkinsfile
2. Update the Tomcat path in the deployment script
3. Ensure Jenkins has access to the Tomcat directory
4. Run the pipeline

## Development vs Production

### Development

In development mode:
- Base path: `/`
- API URL: `http://localhost:8086/expense-tracker-api`
- Hot reload enabled

Run with:
```bash
cd Frontend
npm run dev
```

### Production

In production mode:
- Base path: `/expense-tracker/`
- API URL: `/expense-tracker-api` (proxied through Nginx)
- Optimized build

Build with:
```bash
cd Frontend
npm run build
```

## Environment Variables

### Backend

Configure in `backend/src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/expense_tracker
spring.datasource.username=root
spring.datasource.password=password
```

### Frontend

Create `.env` file in the Frontend directory:

```env
VITE_API_URL=/expense-tracker-api
```

## Troubleshooting

### Check Backend Health

```bash
curl http://localhost:8086/expense-tracker-api/health
```

### Check Frontend

```bash
curl http://localhost/expense-tracker/
```

### View Logs

Docker:
```bash
docker-compose logs -f
```

Tomcat:
```bash
tail -f /path/to/tomcat/logs/catalina.out
```

## Support

For additional issues, check:
- Backend logs in `backend/target/`
- Browser console for frontend errors
- Network tab for API requests/responses
- Database connection status

