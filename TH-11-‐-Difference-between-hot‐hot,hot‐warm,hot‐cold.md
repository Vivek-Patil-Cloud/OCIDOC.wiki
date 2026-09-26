# 1. Hot-Hot DR

**Hot-Hot DR** means **both sites are active and capable of serving production traffic simultaneously**.
Both environments are running continuously.

```
                  Users
                    |
              ┌─────┴─────┐
              ↓           ↓
       ┌────────────┐ ┌────────────┐
       │ Primary    │ │ DR Site   │
       │ ACTIVE     │ │ ACTIVE    │
       └────────────┘ └────────────┘
              ↑           ↑
              └──── Data ─┘
                Replication
```

The application traffic can be distributed between both sites.

## **How it works**

Suppose:

* Primary Site = OCI Region A 

* DR Site = OCI Region B 

Both regions have:

* Compute instances 

* Load Balancers 

* Databases 

* Application services 

* Networking 

* Security configuration 

Both sites are **already running**.

Traffic could look like:

```
Users
  |
DNS / Traffic Management
  |
  ├──── 50% → Region A
  |
  └──── 50% → Region B
```

If Region A goes down:

```
Users
  |
DNS / Traffic Management
  |
  └──── 100% → Region B
```

There is no requirement to start the entire DR environment because it is **already active**.

## **Advantages**

* Very low RTO

* Very little downtime 

* Both environments are continuously available 

* Better utilization of DR infrastructure 

* Can handle regional failures effectively 

## **Disadvantages**

* **Highest cost** 

* Requires duplicate infrastructure 

* Application must support multi-site operation 

* Database synchronization can be complex 

* Network and traffic management become more complicated 

## **Example**

A banking or payment application may require very high availability.

```
Region A

Application + DB
     ↕
Replication
     ↕
Region B
Application + DB
```

Both regions are operational.
________________________________________

# 2. Hot-Warm DR

**Hot-Warm DR means the primary site is fully active, while the DR site is already prepared and partially running but is not normally serving full 
production traffic.**

```
                 Users
                   |
             Primary Site
                ACTIVE
                   |
              Replication
                   ↓
              DR Site
          PARTIALLY ACTIVE
```

The DR environment usually has the required infrastructure ready, but some resources may be:

* Scaled down 

* Stopped 


* Running with minimum capacity 

* Waiting for activation 

* Not receiving normal production traffic 

## **Example**

Primary:

```
Region A

Load Balancer
     |
Application Servers
     |
Database
```

DR:

```
Region B

Load Balancer       → Ready
Application Servers → Minimum capacity
Database            → Replicated/Standby
```

If Region A fails, you perform a **failover**.


Before failover:


```
Users → Region A
       ↓
      Active

Region B
       ↓
     Standby
```

After failover:

```
Users → Region B
       ↓
      Active
```

The DR site may need:

* Compute scaling 

* Application startup 

* Database promotion 

* Load Balancer activation/configuration 

* DNS/traffic switching 

* Validation 

Therefore, recovery is **slower than Hot-Hot**.

## **Advantages**

* Lower cost than Hot-Hot 

* Faster recovery than Hot-Cold 

* DR infrastructure is already prepared 

* Good balance between availability and cost 

## **Disadvantages**

* Some downtime during failover 

* Requires failover procedures 

* Some resources may need to be started or scaled 

* DR site is not normally serving full traffic 



________________________________________

# 3. Hot-Cold DR

**Hot-Cold DR means the DR environment is mostly inactive and must be started or restored when a disaster occurs.**

```
                  Users
                    |
              Primary Site
                 ACTIVE
                    |
                Backup
                    ↓
              DR Site
              INACTIVE
```

The DR site may contain:

* Backups 

* Replicated data 

* Terraform code 

* Configuration 

* Images 

* Object Storage backups 

* Infrastructure definitions 

But the complete application environment is **not continuously running**.

## **Example**

Primary:

```
Region A

Compute → Running
Database → Running
Load Balancer → Running
Application → Running
```

DR:

```
Region B

Backups
Terraform
Images
Configuration

Compute → Not running
Application → Not running
Load Balancer → Not serving traffic
```

If the primary site fails:

1.  Provision infrastructure

1. Restore/attach data

3. Start database

4. Start application

5. Configure networking

6. Configure Load Balancer

7. Update DNS/traffic

8. Test application

9. Start production traffic

Therefore, recovery takes considerably longer.

## **Advantages**

* **Lowest cost** 


* Less infrastructure running continuously 

* Suitable for non-critical applications 

* Simple standby environment 

## **Disadvantages**

* **Highest RTO** 

* More manual recovery activities 

* Greater possibility of downtime 

* Data recovery may take time 

* Infrastructure may need to be recreated 

________________________________________

# Main Difference


Feature | Hot-Hot | Hot-Warm | Hot-Cold
-- | -- | -- | --
Primary | Active | Active | Active
DR | Active | Partially   active/ready | Mostly   inactive
Production   traffic | Both sites   can serve | Normally   primary only | Primary only
Failover | Very fast | Moderate | Slow
RTO | Very low | Low/medium | High
RPO | Very low   possible | Low possible | Depends on   backup/replication
Cost | Highest | Medium | Lowest
DR   infrastructure | Fully running | Partially   running | Mostly   stopped/not provisioned
Manual work | Minimal | Moderate | High
Application   startup after disaster | Usually not   required | May be   required | Required
Scaling after   disaster | Minimal | Usually   required | Usually   required
Best suited   for | Critical   systems | Important   business systems | Non-critical   systems



# Real-Time Example

Suppose we have an e-commerce application:

```
Website
   |
Load Balancer
   |
Application
   |
Database
```
________________________________________

## **Hot-Hot**

```
                 Users
                   |
            Traffic Manager
              /         \
             ↓           ↓
        Region A      Region B
         ACTIVE        ACTIVE
           ↕             ↕
             Database
             Replication
```

Both regions are serving customers.

If Region A fails:

```
Users
  |
Region B
  |
Application
  |
Database
```

Very little interruption.
________________________________________

## **Hot-Warm**

```

Users
  |
Region A
  |
Application
  |
Database
  |
Replication
  ↓
Region B
  |
Minimum resources
  |
Standby
```

If Region A fails:

1. Scale Region B

2. Promote database

3. Start/activate application

4. Configure traffic

5. Redirect users

________________________________________

## **Hot-Cold**

```
Users
  |
Region A
  |
Application
  |
Database
  |
Backup
  ↓
Region B

No active application
```

If Region A fails:

```
Provision infrastructure
        ↓
Restore database
        ↓
Start application
        ↓
Configure Load Balancer
        ↓
Update DNS
        ↓
Test
        ↓
Production
````

This takes the longest.

# OCI Example

In OCI, you could design DR using services such as:

* **VCN** 

* **DRG** 

* **Compute** 

* **Load Balancer** 

* **Object Storage** 

* **OCI Database services** 

* **Data Guard** where applicable 

* **DNS / Traffic Management** 

* **Vault** 

* **Monitoring** 

* **Terraform** 

* **OCI Full Stack Disaster Recovery** where supported by the workload 

A simplified architecture:

```
             PRIMARY REGION
        ┌─────────────────────┐
        │ VCN                 │
        │                     │
Users → │ Load Balancer       │
        │       ↓             │
        │ Application         │
        │       ↓             │
        │ Database            │
        └─────────┬───────────┘
                  │
             Replication
                  │
                  ↓
        ┌─────────────────────┐
        │ DR REGION           │
        │                     │
        │ VCN                 │
        │ Load Balancer       │
        │ Application         │
        │ Database            │
        └─────────────────────┘
```

The difference is **how much of the DR region is running and ready**.

# Interview Scenario

**Your production OCI region has completely failed. How will you recover the application?**

**Hot-Hot answer:**

We already have an active environment in the secondary region. I would verify the health of the secondary environment, redirect traffic using the configured DNS or traffic-management mechanism, and validate application and database connectivity.

**Hot-Warm answer:**

I would activate or scale the DR environment, promote or make the replicated database available, start the required application components, 
validate the Load Balancer and backend health, and then redirect traffic to the DR region.

**Hot-Cold answer:**

I would provision or restore the required infrastructure, restore the database and application data from the available backup or replication 
source, start the application components, configure networking and Load Balancer settings, validate the application, and then redirect users to 
the DR environment.



