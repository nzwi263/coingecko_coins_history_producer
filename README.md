# CoinGecko Coins History Producer

A serverless AWS Lambda function that orchestrates the collection of cryptocurrency historical data from CoinGecko by distributing workloads across multiple consumer functions.

## Overview

This producer function serves as the coordinator for fetching historical cryptocurrency data. It receives requests via API Gateway, batches coin data, and distributes the work across multiple SQS queues to consumer functions for parallel processing.

## Features

- **Distributed Processing**: Batches cryptocurrency data and distributes across multiple SQS queues
- **Retry Mechanism**: Handles failed requests through a dedicated retry endpoint
- **MongoDB Integration**: Stores and retrieves coin data and failure records
- **AWS X-Ray Tracing**: Full observability for debugging and monitoring
- **Scalable Architecture**: Designed to handle thousands of cryptocurrency assets

## Architecture

The service exposes two main endpoints:

- `POST /producer` - Initiates the historical data collection process
- `POST /retry` - Retries failed data collection attempts

## Environment Variables

| Variable | Description |
|----------|-------------|
| `MONGODB_RSKYCLUSTER_REGION` | MongoDB Atlas region |
| `MONGODB_RSKYCLUSTER_DATA_API_APP_ID` | MongoDB Data API application ID |
| `MONGODB_RSKYCLUSTER_DATA_API_KEY` | MongoDB Data API key |
| `MONGODB_RSKYCLUSTER_DATA_SOURCE` | MongoDB data source name |
| `MONGODB_RSKYCLUSTER_DATABASE` | Target database name |
| `MONGODB_RSKYCLUSTER_COINGECKO_TARGET_COINS_COLLECTION` | Collection for target coins |
| `MONGODB_RSKYCLUSTER_COINGECKO_COINS_HISTORY_FAILED_COLLECTION` | Collection for failed requests |
| `SQS_QUEUE_REGION` | AWS SQS queue region |
| `SQS_QUEUE_URL` | SQS queue URL for message distribution |

## Deployment

### Prerequisites

- AWS CLI configured with appropriate permissions
- Serverless Framework installed
- Python 3.11

### Install Dependencies

```bash
serverless plugin install -n serverless-python-requirements
```

### Deploy to Development

```bash
serverless deploy \
  --stage dev \
  --param="AWS_REGION=eu-west-1" \
  --param="MONGODB_RSKYCLUSTER_REGION=your-region" \
  --param="MONGODB_RSKYCLUSTER_DATA_API_APP_ID=your-app-id" \
  --param="MONGODB_RSKYCLUSTER_DATA_API_KEY=your-api-key" \
  --param="MONGODB_RSKYCLUSTER_DATA_SOURCE=your-data-source" \
  --param="MONGODB_RSKYCLUSTER_DATABASE=your-database" \
  --param="MONGODB_RSKYCLUSTER_COINGECKO_TARGET_COINS_COLLECTION=target-coins" \
  --param="MONGODB_RSKYCLUSTER_COINGECKO_COINS_HISTORY_FAILED_COLLECTION=failed-coins" \
  --param="SQS_QUEUE_REGION=eu-west-1" \
  --param="SQS_QUEUE_URL=your-queue-url"
```

### Remove Deployment

```bash
serverless remove --stage dev
```

## Testing

Run the test suite:

```bash
pytest
```

## Project Structure

```
├── handler.py              # Main Lambda entry point
├── libs/
│   ├── helpers/            # Utility modules
│   │   ├── constants_helper.py
│   │   ├── mongodb_helper.py
│   │   ├── s3_helper.py
│   │   └── sqs_helper.py
│   └── models/
│       └── model.py        # Core business logic
├── tests/                  # Test files
├── requirements.txt        # Python dependencies
└── serverless.yml          # Serverless configuration
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Run the test suite
6. Submit a pull request
