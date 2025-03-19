# Getting Started with Proximity

### Prerequisites
- Node.js (v18+)
- Python 3.11+
- Docker
- Minikube
- Skaffold
- pnpm (package manager)
- Git
- 6GB+ free RAM

### Installation Steps

1. Clone the Repository
```sh
git clone https://github.com/Active-Matrix/proximity.git
cd proximity
```
2. Environment Setup
```sh
# Install pnpm if not already installed
npm install -g pnpm

# Install project dependencies
pnpm install

# Copy environment configuration
cp .env.example .env
```

3. Infrastructure Setup
```sh
scaffold dev
```
