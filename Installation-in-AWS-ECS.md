### Cloudformation template example
```yaml
AWSTemplateFormatVersion: 2010-09-09
Resources:
  AgentService:
    DependsOn:
    - DcService
    Properties:
      Cluster:
        Fn::GetAtt:
        - Cluster
        - Arn
      DeploymentConfiguration:
        MaximumPercent: 200
        MinimumHealthyPercent: 100
      DeploymentController:
        Type: ECS
      DesiredCount: 1
      LaunchType: FARGATE
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: ENABLED
          SecurityGroups:
          - Ref: DefaultNetwork
          Subnets:
          - {SUBNETID}
      PlatformVersion: 1.4.0
      PropagateTags: SERVICE
      SchedulingStrategy: REPLICA
      ServiceRegistries:
      - RegistryArn:
          Fn::GetAtt:
          - AgentServiceDiscoveryEntry
          - Arn
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.service
        Value: agent
      TaskDefinition:
        Ref: AgentTaskDefinition
      EnableExecuteCommand: true
    Type: AWS::ECS::Service
  AgentServiceDiscoveryEntry:
    Properties:
      Description: '"agent" service discovery entry in Cloud Map'
      DnsConfig:
        DnsRecords:
        - TTL: 60
          Type: A
        RoutingPolicy: MULTIVALUE
      HealthCheckCustomConfig:
        FailureThreshold: 1
      Name: agent
      NamespaceId:
        Ref: CloudMap
    Type: AWS::ServiceDiscovery::Service
  AgentTaskDefinition:
    Properties:
      ContainerDefinitions:
      - Command:
        - us-east-1.compute.internal
        - agent-ecs.local
        Essential: false
        Image: docker/ecs-searchdomain-sidecar:1.0
        LogConfiguration:
          LogDriver: awslogs
          Options:
            awslogs-group:
              Ref: LogGroup
            awslogs-region:
              Ref: AWS::Region
            awslogs-stream-prefix: agent-ecs
        Name: Agent_ResolvConf_InitContainer
      - DependsOn:
        - Condition: SUCCESS
          ContainerName: Agent_ResolvConf_InitContainer
        Essential: true
        Image: docker.io/anodot/daria:latest@sha256:df5046f858e7d3a79881f9a33838974f103dc82e416063d6554217bb1c6a834b
        LinuxParameters: {}
        LogConfiguration:
          LogDriver: awslogs
          Options:
            awslogs-group:
              Ref: LogGroup
            awslogs-region:
              Ref: AWS::Region
            awslogs-stream-prefix: agent-ecs
        Name: agent
        Environment:
        - Name: LISTEN_PORT
          Value: 8080
      Cpu: "1024"
      ExecutionRoleArn:
        Ref: AgentTaskExecutionRole
      TaskRoleArn:
        Ref: AgentTaskExecutionRole
      Family: agent-ecs-agent
      Memory: "2048"
      NetworkMode: awsvpc
      RequiresCompatibilities:
      - FARGATE
    Type: AWS::ECS::TaskDefinition
  AgentTaskExecutionRole:
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Action:
          - sts:AssumeRole
          Condition: {}
          Effect: Allow
          Principal:
            Service: ecs-tasks.amazonaws.com
        Version: 2012-10-17
      ManagedPolicyArns:
      - arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
      - arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
      - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.service
        Value: agent
    Type: AWS::IAM::Role
  AgentdataAccessPoint:
    Properties:
      AccessPointTags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.volume
        Value: agent-data
      - Key: Name
        Value: agent-ecs_agent-data
      FileSystemId:
        Ref: AgentdataFilesystem
    Type: AWS::EFS::AccessPoint
  AgentdataFilesystem:
    DeletionPolicy: Retain
    Properties:
      Encrypted: true
      FileSystemTags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.volume
        Value: agent-data
      - Key: Name
        Value: agent-ecs_agent-data
    Type: AWS::EFS::FileSystem
  AgentdataNFSMountTarget:
    Properties:
      FileSystemId:
        Ref: AgentdataFilesystem
      SecurityGroups:
      - Ref: DefaultNetwork
      SubnetId: {SUBNETID}
    Type: AWS::EFS::MountTarget
  CloudMap:
    Properties:
      Description: Service Map for Docker Compose project agent-ecs
      Name: agent-ecs.local
      Vpc: {VPCID}
    Type: AWS::ServiceDiscovery::PrivateDnsNamespace
  Cluster:
    Properties:
      ClusterName: agent-ecs
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
    Type: AWS::ECS::Cluster
  DbService:
    DependsOn:
    - AgentdataNFSMountTarget
    Properties:
      Cluster:
        Fn::GetAtt:
        - Cluster
        - Arn
      DeploymentConfiguration:
        MaximumPercent: 200
        MinimumHealthyPercent: 100
      DeploymentController:
        Type: ECS
      DesiredCount: 1
      LaunchType: FARGATE
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: ENABLED
          SecurityGroups:
          - Ref: DefaultNetwork
          Subnets:
          - {SUBNETID}
      PlatformVersion: 1.4.0
      PropagateTags: SERVICE
      SchedulingStrategy: REPLICA
      ServiceRegistries:
      - RegistryArn:
          Fn::GetAtt:
          - DbServiceDiscoveryEntry
          - Arn
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.service
        Value: db
      TaskDefinition:
        Ref: DbTaskDefinition
    Type: AWS::ECS::Service
  DbServiceDiscoveryEntry:
    Properties:
      Description: '"db" service discovery entry in Cloud Map'
      DnsConfig:
        DnsRecords:
        - TTL: 60
          Type: A
        RoutingPolicy: MULTIVALUE
      HealthCheckCustomConfig:
        FailureThreshold: 1
      Name: db
      NamespaceId:
        Ref: CloudMap
    Type: AWS::ServiceDiscovery::Service
  DbTaskDefinition:
    Properties:
      ContainerDefinitions:
      - Command:
        - us-east-1.compute.internal
        - agent-ecs.local
        Essential: false
        Image: docker/ecs-searchdomain-sidecar:1.0
        LogConfiguration:
          LogDriver: awslogs
          Options:
            awslogs-group:
              Ref: LogGroup
            awslogs-region:
              Ref: AWS::Region
            awslogs-stream-prefix: agent-ecs
        Name: Db_ResolvConf_InitContainer
      - DependsOn:
        - Condition: SUCCESS
          ContainerName: Db_ResolvConf_InitContainer
        Environment:
        - Name: POSTGRES_DB
          Value: agent
        - Name: POSTGRES_PASSWORD
          Value: agent
        - Name: POSTGRES_USER
          Value: agent
        Essential: true
        Image: docker.io/library/postgres:latest@sha256:2b87b5bb55589540f598df6ec5855e5c15dd13628230a689d46492c1d433c4df
        LinuxParameters: {}
        LogConfiguration:
          LogDriver: awslogs
          Options:
            awslogs-group:
              Ref: LogGroup
            awslogs-region:
              Ref: AWS::Region
            awslogs-stream-prefix: agent-ecs
        MountPoints:
        - ContainerPath: /var/lib/postgresql/data
          SourceVolume: agent-data
        Name: db
      Cpu: "2048"
      ExecutionRoleArn:
        Ref: DbTaskExecutionRole
      Family: agent-ecs-db
      Memory: "4096"
      NetworkMode: awsvpc
      RequiresCompatibilities:
      - FARGATE
      TaskRoleArn:
        Ref: DbTaskRole
      Volumes:
      - EFSVolumeConfiguration:
          AuthorizationConfig:
            AccessPointId:
              Ref: AgentdataAccessPoint
            IAM: ENABLED
          FilesystemId:
            Ref: AgentdataFilesystem
          TransitEncryption: ENABLED
        Name: agent-data
    Type: AWS::ECS::TaskDefinition
  DbTaskExecutionRole:
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Action:
          - sts:AssumeRole
          Condition: {}
          Effect: Allow
          Principal:
            Service: ecs-tasks.amazonaws.com
        Version: 2012-10-17
      ManagedPolicyArns:
      - arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
      - arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.service
        Value: db
    Type: AWS::IAM::Role
  DbTaskRole:
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Action:
          - sts:AssumeRole
          Condition: {}
          Effect: Allow
          Principal:
            Service: ecs-tasks.amazonaws.com
        Version: 2012-10-17
      Policies:
      - PolicyDocument:
          Statement:
          - Action:
            - elasticfilesystem:ClientMount
            - elasticfilesystem:ClientWrite
            - elasticfilesystem:ClientRootAccess
            Condition:
              StringEquals:
                elasticfilesystem:AccessPointArn:
                  Ref: AgentdataAccessPoint
            Effect: Allow
            Principal: {}
            Resource:
            - Fn::GetAtt:
              - AgentdataFilesystem
              - Arn
          Version: 2012-10-17
        PolicyName: DbAgentdataVolumeMountPolicy
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.service
        Value: db
    Type: AWS::IAM::Role
  DcService:
    DependsOn:
    - SdcdataNFSMountTarget
    Properties:
      Cluster:
        Fn::GetAtt:
        - Cluster
        - Arn
      DeploymentConfiguration:
        MaximumPercent: 200
        MinimumHealthyPercent: 100
      DeploymentController:
        Type: ECS
      DesiredCount: 1
      LaunchType: FARGATE
      NetworkConfiguration:
        AwsvpcConfiguration:
          AssignPublicIp: ENABLED
          SecurityGroups:
          - Ref: DefaultNetwork
          Subnets:
          - {SUBNETID}
      PlatformVersion: 1.4.0
      PropagateTags: SERVICE
      SchedulingStrategy: REPLICA
      ServiceRegistries:
      - RegistryArn:
          Fn::GetAtt:
          - DcServiceDiscoveryEntry
          - Arn
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.service
        Value: dc
      TaskDefinition:
        Ref: DcTaskDefinition
    Type: AWS::ECS::Service
  DcServiceDiscoveryEntry:
    Properties:
      Description: '"dc" service discovery entry in Cloud Map'
      DnsConfig:
        DnsRecords:
        - TTL: 60
          Type: A
        RoutingPolicy: MULTIVALUE
      HealthCheckCustomConfig:
        FailureThreshold: 1
      Name: dc
      NamespaceId:
        Ref: CloudMap
    Type: AWS::ServiceDiscovery::Service
  DcTaskDefinition:
    Properties:
      ContainerDefinitions:
      - Command:
        - us-east-1.compute.internal
        - agent-ecs.local
        Essential: false
        Image: docker/ecs-searchdomain-sidecar:1.0
        LogConfiguration:
          LogDriver: awslogs
          Options:
            awslogs-group:
              Ref: LogGroup
            awslogs-region:
              Ref: AWS::Region
            awslogs-stream-prefix: agent-ecs
        Name: Dc_ResolvConf_InitContainer
      - DependsOn:
        - Condition: SUCCESS
          ContainerName: Dc_ResolvConf_InitContainer
        Environment:
        - Name: DC_CONF_RUNNER_THREAD_POOL_SIZE
          Value: "500"
        - Name: SDC_JAVA_OPTS
          Value: ' -Xmx4096m -Xms4096m -server'
        Essential: true
        Image: docker.io/anodot/streamsets:latest@sha256:9abafd95852cf6f3f64a888f8cbc9aae6b49e06e768e35df81c2637030310dc9
        LinuxParameters: {}
        LogConfiguration:
          LogDriver: awslogs
          Options:
            awslogs-group:
              Ref: LogGroup
            awslogs-region:
              Ref: AWS::Region
            awslogs-stream-prefix: agent-ecs
        MountPoints:
        - ContainerPath: /data
          SourceVolume: sdc-data
        Name: dc
        Ulimits:
        - HardLimit: 32768
          Name: nofile
          SoftLimit: 32768
      Cpu: "2048"
      ExecutionRoleArn:
        Ref: DcTaskExecutionRole
      Family: agent-ecs-dc
      Memory: "6144"
      NetworkMode: awsvpc
      RequiresCompatibilities:
      - FARGATE
      TaskRoleArn:
        Ref: DcTaskRole
      Volumes:
      - EFSVolumeConfiguration:
          AuthorizationConfig:
            AccessPointId:
              Ref: SdcdataAccessPoint
            IAM: ENABLED
          FilesystemId:
            Ref: SdcdataFilesystem
          TransitEncryption: ENABLED
        Name: sdc-data
    Type: AWS::ECS::TaskDefinition
  DcTaskExecutionRole:
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Action:
          - sts:AssumeRole
          Condition: {}
          Effect: Allow
          Principal:
            Service: ecs-tasks.amazonaws.com
        Version: 2012-10-17
      ManagedPolicyArns:
      - arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
      - arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.service
        Value: dc
    Type: AWS::IAM::Role
  DcTaskRole:
    Properties:
      AssumeRolePolicyDocument:
        Statement:
        - Action:
          - sts:AssumeRole
          Condition: {}
          Effect: Allow
          Principal:
            Service: ecs-tasks.amazonaws.com
        Version: 2012-10-17
      Policies:
      - PolicyDocument:
          Statement:
          - Action:
            - elasticfilesystem:ClientMount
            - elasticfilesystem:ClientWrite
            - elasticfilesystem:ClientRootAccess
            Condition:
              StringEquals:
                elasticfilesystem:AccessPointArn:
                  Ref: SdcdataAccessPoint
            Effect: Allow
            Principal: {}
            Resource:
            - Fn::GetAtt:
              - SdcdataFilesystem
              - Arn
          Version: 2012-10-17
        PolicyName: DcSdcdataVolumeMountPolicy
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.service
        Value: dc
    Type: AWS::IAM::Role
  DefaultNetwork:
    Properties:
      GroupDescription: agent-ecs Security Group for default network
      Tags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.network
        Value: agent-ecs_default
      VpcId: {VPCID}
    Type: AWS::EC2::SecurityGroup
  DefaultNetworkIngress:
    Properties:
      Description: Allow communication within network default
      GroupId:
        Ref: DefaultNetwork
      IpProtocol: "-1"
      SourceSecurityGroupId:
        Ref: DefaultNetwork
    Type: AWS::EC2::SecurityGroupIngress
  LogGroup:
    Properties:
      LogGroupName: /docker-compose/agent-ecs
    Type: AWS::Logs::LogGroup
  SdcdataAccessPoint:
    Properties:
      AccessPointTags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.volume
        Value: sdc-data
      - Key: Name
        Value: agent-ecs_sdc-data
      FileSystemId:
        Ref: SdcdataFilesystem
      PosixUser: 
        Gid: 20159
        Uid: 20159
      RootDirectory:
        Path: '/sdc'
        CreationInfo: 
          OwnerGid: 20159
          OwnerUid: 20159
          Permissions: 775
    Type: AWS::EFS::AccessPoint
  SdcdataFilesystem:
    DeletionPolicy: Retain
    Properties:
      Encrypted: true
      FileSystemTags:
      - Key: com.docker.compose.project
        Value: agent-ecs
      - Key: com.docker.compose.volume
        Value: sdc-data
      - Key: Name
        Value: agent-ecs_sdc-data
    Type: AWS::EFS::FileSystem
  SdcdataNFSMountTarget:
    Properties:
      FileSystemId:
        Ref: SdcdataFilesystem
      SecurityGroups:
      - Ref: DefaultNetwork
      SubnetId: {SUBNETID}
    Type: AWS::EFS::MountTarget
```

Replace `{VPCID}` and `{SUBNETID}` with your vpc and subnet ids which have access to the internet to pull docker images

### Access the agent
```
aws ecs execute-command --cluster agent-ecs --task {TASKID} --container agent --command "/bin/bash" --interactive
```
Replace {TASKID} with the id of the task created for the agent service