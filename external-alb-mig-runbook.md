# Runbook: Configure an External Application Load Balancer with a MIG Backend

## Runbook Goal

Configure a public, global external Application Load Balancer in Google Cloud using one or more managed instance groups as the backend. The end state is a working HTTP load balancer listening on port 80, routing traffic to healthy VM instances in the selected MIG backend.

## Prerequisites

Before starting, confirm the following are ready:

1. Access to the correct GCP project
2. Required IAM permissions to create and manage:
   1. Load balancers
   2. Backend services
   3. Forwarding rules
   4. Health checks
   5. Managed instance groups
3. A properly configured instance template
4. One or more properly configured MIGs
5. MIGs deployed in the desired region and zones
6. VM instances are running and serving HTTP traffic on port 80
7. A named port configured on the MIG, preferably:

   ```text
   http:80
   ```

8. A health check for the load balancer, or enough information to create one during backend setup
9. Autoscaling configured on the MIG if required for the assignment or workload

## Process Overview

```text
Client
  ↓
External Application Load Balancer
  ↓
Frontend configuration
  ↓
Routing rules
  ↓
Backend service
  ↓
Managed instance group
  ↓
VM instances
```

## Runbook Steps

### 1. Navigate to Load Balancing

1. Open the Google Cloud Console.
2. Confirm you are in the correct project.
3. In the search bar, search for:

   ```text
   Load balancing
   ```

4. Open the **Load balancing** page.
5. Click **Create load balancer**.

### 2. Select Load Balancer Type

Choose the following options:

| Setting | Value |
|---|---|
| Load balancer type | Application Load Balancer HTTP/HTTPS |
| Facing | Public facing external |
| Workload type | Best for global workloads |
| Deployment mode | Global external Application Load Balancer |

Click **Configure**.

### 3. Name the Load Balancer

Enter a clear name for the load balancer.

Example:

```text
week9-external-alb
```

Use a name that makes the purpose easy to identify later.

### 4. Configure the Frontend

In the **Frontend configuration** section, configure the listener.

| Setting | Value |
|---|---|
| Name | Use a clear frontend name |
| Protocol | HTTP |
| IP version | IPv4 |
| IP address | Ephemeral Automatic |
| Port | 80 |

Example frontend name:

```text
week9-http-frontend
```

Save or confirm the frontend configuration.

### 5. Configure the Backend Service

In the **Backend configuration** section, create a new backend service.

| Setting | Value |
|---|---|
| Backend service name | Use a clear backend name |
| Backend type | Instance group |
| Protocol | HTTP |
| Named port | http |
| Timeout | 30 seconds |
| IP address selection policy | Only IPv4 |
| Health check | Select existing ALB health check or create one |

Example backend service name:

```text
week9-mig-backend-service
```

### 6. Add the MIG as a Backend

Under the backend service, add the managed instance group.

| Setting | Value |
|---|---|
| IP stack type | IPv4 single stack |
| Instance group | Select the correct regional MIG |
| Port number | 80 |
| Balancing mode | Rate |
| Traffic duration | Default short |
| Maximum RPS | 10 |
| Scope | Per instance |
| Backend preference level | None |

If there are additional MIGs, repeat this same backend configuration process for each one.

### 7. Confirm Optional Backend Features

For this runbook, leave the following options disabled unless the assignment or architecture requires them:

| Feature | Setting |
|---|---|
| Cloud CDN | Unchecked |
| Logging | Unchecked |
| Identity Aware Proxy | Unchecked |
| Cloud Armor | None |

### 8. Configure Routing Rules

In the **Routing rules** section, use:

| Setting | Value |
|---|---|
| Mode | Simple host and path rule |

For this runbook, route traffic to the backend service created earlier.

Use the default rule unless multiple services or path based routing are required.

Example:

```text
/* → week9-mig-backend-service
```

### 9. Review and Create

1. Review the full load balancer configuration.
2. Confirm the frontend is listening on HTTP port 80.
3. Confirm the backend service points to the correct MIG.
4. Confirm the backend service uses the correct health check.
5. Confirm the routing rule points to the correct backend service.
6. Click **Create**.

### 10. Validate the Load Balancer

After creation completes:

1. Return to the Load balancing page.
2. Open the new load balancer.
3. Confirm the backend health status is healthy.
4. Copy the frontend IP address.
5. Open a browser and test:

   ```text
   http://LOAD_BALANCER_IP
   ```

Expected result:

```text
The application or web server running on the MIG instances should load successfully.
```

## Validation Checklist

Use this checklist before considering the runbook complete.

| Check | Expected Result |
|---|---|
| Load balancer created | Yes |
| Frontend protocol | HTTP |
| Frontend port | 80 |
| Frontend IP | IPv4 ephemeral |
| Backend type | Instance group |
| Backend MIG selected | Correct MIG |
| Named port | http |
| Port number | 80 |
| Health check attached | Yes |
| Backend health | Healthy |
| Routing mode | Simple host and path rule |
| Test URL works | Yes |

## Common Issues

| Issue | Likely Cause | Fix |
|---|---|---|
| Backend shows unhealthy | App not responding on port 80 | Verify web server is running on MIG instances |
| Backend shows unhealthy | Health check path or port is wrong | Update the health check |
| Load balancer returns error | Routing rule points to wrong backend | Check URL map and backend service |
| No response from frontend IP | Frontend or forwarding rule misconfigured | Verify protocol, port, and IP |
| Backend service cannot find named port | MIG named port missing | Add named port `http:80` to the MIG |
| Traffic does not reach instances | Firewall rule missing | Allow HTTP traffic to backend instances if needed |

## Teardown Order

Delete resources in this order to avoid dependency issues:

1. Load balancer and related frontend/backend resources
2. Backend service
3. Health check if no longer needed
4. Managed instance group
5. Instance template

