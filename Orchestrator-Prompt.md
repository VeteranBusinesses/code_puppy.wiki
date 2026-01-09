Analyze the code_puppy code base located in the current directory and propose how we could accomplish the following requirement:

I want to add new functionality to code_puppy that creates an "agent orchestrator" functionality that allows orchestrating multiple agents in parallel, if necessary, to solve problems at the same time. 

For example:

I want to build a nuxt 4 utilizing nitro for server API and SSR, Nuxt UI for the UI, Prisma ORM & kysely.

I want the agent to determine the best set of specialized senior software engineering agents to accomplish the task or tasks provided. An example could be that one specializes in MySQL, the next agent is a senior software engineer that specializes in MySQL, Prisma ORM, Kysley Query Builder, Node, TypeScript, Nuxt 4 / Vue 3, GraphQL & REST best practices, and all non-UI tasks. The third agent specializes Nuxt UI and uses the Nuxt UI MCP server. A fourth is a QA expert in Unit Testing, Integration Testing, and E2E Testing.

I want the orchestrator to be able to analyze the requirements, propose solutions, provide all technical documentation, and delegate tasks to the correct agents whether defined within code_puppy, or not. If they are not currently in code puppy, use the agent-creator agent to add new agents on the fly.

Provide your analysis on the best way to approach this