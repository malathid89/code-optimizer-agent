# code-optimizer-agent
Code Optimizer agent to review code and provide the feedback and fixes
# 🤖 Code Optimizer AI

<div align="center">

![Code Optimizer AI Banner](https://via.placeholder.com/800x200/4A90E2/ffffff?text=Code+Optimizer+AI)

**An intelligent, open-source AI agent that automatically analyzes your GitHub Pull Requests and suggests code optimizations**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

[Features](#-features) • [Demo](#-demo) • [Quick Start](#-quick-start) • [Architecture](#-architecture) • [Contributing](#-contributing)

</div>

---

## 🌟 What is Code Optimizer AI?

Code Optimizer AI is an **agentic AI system** that acts as your automated code reviewer. It monitors your GitHub repositories, analyzes pull requests in real-time, detects optimization opportunities, and posts actionable improvement suggestions directly on your PRs.

Think of it as having an expert developer reviewing every line of code you commit—**automatically, intelligently, and for free**.

### 🎯 Key Benefits

- **🚀 Improve Code Quality**: Automatically detect inefficient patterns, redundant logic, and optimization opportunities
- **📚 Educational**: Learn best practices through detailed explanations with every suggestion
- **⚡ Fast Feedback**: Get instant code reviews without waiting for human reviewers
- **🔒 Privacy-Focused**: Run locally or self-host—your code never needs to leave your infrastructure
- **🌱 Continuous Learning**: Adapts to your codebase patterns and coding standards
- **💰 Cost-Effective**: Free tier usage with Google Gemini API

---

## ✨ Features

### 🔍 **Current Capabilities (v1.0 MVP)**

- ✅ **Duplicate Code Detection**: Finds similar code blocks that should be refactored into reusable functions
- ✅ **Loop Optimization**: Identifies inefficient loops and suggests Pythonic alternatives (list comprehensions, generators)
- ✅ **Unused Code Detection**: Catches unused imports, variables, and dead code
- ✅ **AI-Powered Explanations**: Uses Google Gemini to generate human-friendly explanations
- ✅ **GitHub Integration**: Automatically comments on pull requests with inline suggestions
- ✅ **Language Support**: Python (with more languages coming soon!)
- ✅ **Configurable Rules**: Customize which analyzers to run and their sensitivity

### 🚧 **Coming Soon (v2.0)**

- 🔜 **Multi-Language Support**: JavaScript, TypeScript, Java, Go, Rust
- 🔜 **Security Analysis**: Detect common security vulnerabilities (SQL injection, XSS, etc.)
- 🔜 **Performance Profiling**: Suggest performance improvements based on complexity analysis
- 🔜 **Learning Engine**: Track accepted/rejected suggestions to improve over time
- 🔜 **Custom Rules**: Define your own optimization patterns
- 🔜 **Dashboard**: Web UI for analytics and insights
- 🔜 **VS Code Extension**: Run analysis locally before committing

---

## 🎬 Demo

### Example PR Comment

When you submit a pull request, Code Optimizer AI analyzes your code and posts comments like this:

```python
# Your Code
def process_users(users):
    result = []
    for user in users:
        for order in user.orders:
            if order.status == 'pending':
                result.append(order)
    return result
```

**💡 Code Optimizer AI's Comment:**

> **Optimization Opportunity Detected**
> 
> **Issue**: Nested loop with O(n×m) complexity
> 
> **Suggestion**: This can be optimized using list comprehension:
> 
> ```python
> def process_users(users):
>     return [
>         order 
>         for user in users 
>         for order in user.orders 
>         if order.status == 'pending'
>     ]
> ```
> 
> **Impact**: 
> - ⚡ More Pythonic and readable
> - 📈 Potentially faster execution
> - 🧹 Cleaner code with less boilerplate
> 
> **Learn more**: [List Comprehensions in Python](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions)

### Live Demo

🎥 **[Watch 2-minute demo video](#)** _(coming soon)_

🔗 **[Try it on our demo repository](#)** _(coming soon)_

---

## 🚀 Quick Start

### Prerequisites

- Python 3.10 or higher
- GitHub account
- Google Gemini API key (free tier available)

### Installation

#### **Option 1: Local Development (Recommended for testing)**

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/code-optimizer-ai.git
cd code-optimizer-ai

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up environment variables
cp .env.example .env
# Edit .env and add your API keys:
#   GEMINI_API_KEY=your_gemini_api_key
#   GITHUB_TOKEN=your_github_token
#   WEBHOOK_SECRET=your_webhook_secret

# 5. Run the application
python src/main.py

# 6. Expose webhook using ngrok (in another terminal)
ngrok http 5000
```

#### **Option 2: Docker (Recommended for production)**

```bash
# 1. Clone and configure
git clone https://github.com/yourusername/code-optimizer-ai.git
cd code-optimizer-ai
cp .env.example .env
# Edit .env with your API keys

# 2. Run with Docker Compose
docker-compose up -d

# Your service is now running on http://localhost:5000
```

### Configuration

#### **1. Get API Keys**

**Google Gemini API Key** (Free):
1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Click "Get API Key"
3. Create a new API key
4. Copy the key to your `.env` file

**GitHub Personal Access Token**:
1. Go to GitHub Settings → Developer Settings → Personal Access Tokens
2. Create new token with `repo` scope
3. Copy the token to your `.env` file

#### **2. Set Up GitHub Webhook**

1. Go to your repository → Settings → Webhooks
2. Click "Add webhook"
3. Configure:
   - **Payload URL**: `https://your-ngrok-url.ngrok.io/webhook/github` (or your production URL)
   - **Content type**: `application/json`
   - **Secret**: Use the `WEBHOOK_SECRET` from your `.env`
   - **Events**: Select "Pull requests" only
4. Click "Add webhook"

#### **3. Test It!**

1. Create a test branch in your repository
2. Add some inefficient code (see [examples/](examples/))
3. Create a pull request
4. Watch Code Optimizer AI comment on your PR! 🎉

---

## 📖 Usage

### Basic Usage

Once configured, Code Optimizer AI runs automatically:

1. **Open a Pull Request** → Webhook triggers analysis
2. **AI Analyzes Code** → Detects issues and generates suggestions
3. **Comments Posted** → Inline comments appear on your PR
4. **Review & Apply** → Accept suggestions or discuss with the AI

### Configuration Options

Edit `config/config.yaml` to customize behavior:

```yaml
# Which analyzers to run
analyzers:
  duplicate_code:
    enabled: true
    similarity_threshold: 0.85
  
  loop_optimization:
    enabled: true
    suggest_comprehensions: true
  
  unused_code:
    enabled: true
    check_imports: true
    check_variables: true

# AI settings
ai:
  provider: gemini  # Options: gemini, claude, openai
  model: gemini-2.0-flash-exp
  max_tokens: 1000
  temperature: 0.3

# GitHub settings
github:
  post_inline_comments: true
  post_review_summary: true
  auto_label_prs: true
```

### Per-Repository Configuration

Add a `.code-optimizer.yaml` file to any repository to override settings:

```yaml
# .code-optimizer.yaml
analyzers:
  duplicate_code:
    enabled: false  # Disable for this repo
  
  loop_optimization:
    similarity_threshold: 0.9  # Stricter threshold
```

---

## 🏗️ Architecture

Code Optimizer AI uses a **layered, modular architecture** for maximum expandability:

```
┌─────────────────────────────┐
│     GitHub Webhooks         │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│   1️⃣ Ingestion Layer        │  ← Receives & validates events
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│   3️⃣ Orchestration Layer    │  ← Decides what to analyze
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│   4️⃣ Analysis Layer         │  ← Detects code issues
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│   5️⃣ AI Reasoning Layer     │  ← Generates suggestions (Gemini)
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│   6️⃣ Formatting Layer       │  ← Processes & prioritizes
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│   7️⃣ Action Layer           │  ← Posts to GitHub
└─────────────────────────────┘
```

**Key Design Principles:**

- 🔌 **Pluggable Analyzers**: Easy to add new code analysis patterns
- 🧩 **Modular Layers**: Each layer has a single, clear responsibility
- 🔄 **Feedback Loop**: Learns from user interactions (coming in v2.0)
- 🎯 **Agentic Design**: Makes autonomous decisions about what to analyze

📚 **[Read detailed architecture docs →](docs/architecture.md)**

---

## 🛠️ Development

### Project Structure

```
code-optimizer-ai/
├── src/
│   ├── layer1_ingestion/      # Webhook receiver
│   ├── layer3_orchestration/  # Main decision logic
│   ├── layer4_analysis/       # Code analyzers
│   │   └── analyzers/         # Individual analyzer plugins
│   ├── layer5_ai/             # LLM integration
│   ├── layer6_formatting/     # Suggestion processing
│   ├── layer7_action/         # GitHub integration
│   ├── layer8_persistence/    # Data storage
│   ├── layer9_observability/  # Logging & metrics
│   └── layer10_config/        # Configuration management
├── tests/                     # Test suite
├── config/                    # Configuration files
├── docs/                      # Documentation
└── examples/                  # Example code samples
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test file
pytest tests/unit/test_analyzers.py

# Run integration tests
pytest tests/integration/
```

### Adding a New Analyzer

1. Create a new file in `src/layer4_analysis/analyzers/`
2. Inherit from `BaseAnalyzer`
3. Implement the `analyze()` method
4. Register in the orchestrator

Example:

```python
# src/layer4_analysis/analyzers/my_analyzer.py
from src.layer4_analysis.base_analyzer import BaseAnalyzer

class MyAnalyzer(BaseAnalyzer):
    def supports(self, language: str) -> bool:
        return language == 'python'
    
    def analyze(self, code: str, context: dict) -> List[Issue]:
        issues = []
        # Your analysis logic here
        return issues
```

📚 **[Read contributing guide →](CONTRIBUTING.md)**

---

## 🤝 Contributing

We love contributions! Code Optimizer AI is built by the community, for the community.

### How to Contribute

1. 🍴 **Fork the repository**
2. 🌱 **Create a feature branch** (`git checkout -b feature/amazing-analyzer`)
3. 💻 **Make your changes**
4. ✅ **Add tests** for your changes
5. 📝 **Update documentation** if needed
6. 🚀 **Submit a pull request**

### Good First Issues

Looking for where to start? Check out issues labeled [`good first issue`](https://github.com/yourusername/code-optimizer-ai/labels/good%20first%20issue).

### Development Setup

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install

# Run code formatting
black src/ tests/
isort src/ tests/

# Run linting
flake8 src/ tests/
mypy src/
```

### Code of Conduct

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

---

## 📊 Roadmap

### ✅ v1.0 - MVP (Current)
- [x] Python support
- [x] 3 core analyzers
- [x] GitHub PR integration
- [x] Gemini AI integration
- [x] Basic configuration

### 🚧 v1.5 - Enhanced Features (Next)
- [ ] JavaScript/TypeScript support
- [ ] 5+ additional analyzers
- [ ] Performance profiling
- [ ] Security vulnerability detection
- [ ] CI/CD integration examples

### 🔮 v2.0 - Intelligence & Scale
- [ ] Learning engine (learns from feedback)
- [ ] MySQL database integration
- [ ] Multi-model AI support (Claude, GPT-4)
- [ ] Dashboard/Web UI
- [ ] VS Code extension
- [ ] Custom rule builder

### 🌟 v3.0 - Enterprise Features
- [ ] Team analytics
- [ ] Role-based access control
- [ ] Slack/Discord notifications
- [ ] Custom integrations (GitLab, Bitbucket)
- [ ] SaaS offering

---

## 📈 Performance & Limits

### Free Tier (Google Gemini)
- ✅ 1,500 requests per day
- ✅ 1,000,000 tokens per day
- ✅ Perfect for small to medium teams
- ✅ No credit card required

### Typical Usage
- **Small PR** (1-3 files): ~1 request, ~500 tokens
- **Medium PR** (4-10 files): ~3 requests, ~1,500 tokens
- **Large PR** (10+ files): ~5-10 requests, ~3,000 tokens

**Estimated capacity**: ~150-300 PRs per day on free tier

---

## 🔒 Privacy & Security

### Data Handling
- ✅ **Code sent to Gemini API** for analysis (review [Google's data usage policy](https://ai.google.dev/gemini-api/terms))
- ✅ **Option to self-host** with local LLM (Ollama support coming)
- ✅ **No data stored** by default (optional local storage for learning)
- ✅ **Webhook signature validation** for security
- ✅ **Secrets in environment variables** (never committed)

### Security Best Practices
- 🔐 Use webhook secrets
- 🔐 Rotate API keys regularly
- 🔐 Run in isolated environments
- 🔐 Review permissions (minimal required scopes)

---

## 🙏 Acknowledgments

Built with amazing open-source tools:
- [FastAPI](https://fastapi.tiangolo.com/) - Modern web framework
- [PyGithub](https://pygithub.readthedocs.io/) - GitHub API wrapper
- [Google Gemini](https://ai.google.dev/) - AI-powered suggestions
- [tree-sitter](https://tree-sitter.github.io/) - Code parsing (future)

Special thanks to all [contributors](https://github.com/yourusername/code-optimizer-ai/graphs/contributors)! 🎉

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Support & Community

- 📖 **[Documentation](docs/)** - Comprehensive guides
- 💬 **[GitHub Discussions](https://github.com/yourusername/code-optimizer-ai/discussions)** - Ask questions, share ideas
- 🐛 **[Issue Tracker](https://github.com/yourusername/code-optimizer-ai/issues)** - Report bugs, request features
- 🐦 **[Twitter](#)** - Follow for updates
- 📧 **Email**: support@code-optimizer-ai.dev

---

## ⭐ Star History

If you find this project useful, please consider giving it a star! ⭐

[![Star History Chart](https://api.star-history.com/svg?repos=yourusername/code-optimizer-ai&type=Date)](https://star-history.com/#yourusername/code-optimizer-ai&Date)

---

<div align="center">

**Built with ❤️ by the open-source community**

[⬆ Back to Top](#-code-optimizer-ai)

</div>