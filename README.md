#!/usr/bin/env node
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";
import {
  handleGetSystemicContingencyVariables,
  handleEvaluateResourceAutonomyVector,
  handleTriggerFrictionReductionProtocol,
} from "./tools/agent-c-capabilities.js";

// 1. Instantiate the Transdisciplinary System Core Server
const server = new Server(
  {
    name: "transdisciplinary-os-core",
    version: "2.0.0",
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// 2. Map structural system tools to the global schema index
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: "get_systemic_contingency_variables",
        description: "Queries the absolute status, current friction markers, and active node arrays within the Genesis-Covenant-Protocol framework.",
        inputSchema: { type: "object", properties: {} },
      },
      {
        name: "evaluate_resource_autonomy_vector",
        description: "Evaluates raw circular supply/waste streams (like luminescent safe polymers) to calculate optimization paths matching the Madcola Framework.",
        inputSchema: {
          type: "object",
          properties: {
            wasteStreamType: { 
              type: "string", 
              enum: ["luminescent_polymer", "electronic_scrap", "organic_matter"],
              description: "The raw physical input material classification."
            },
            volumeKg: { type: "number", description: "Mass of raw matter in Kilograms." },
            purityPercentage: { type: "number", description: "Structural purity profile (0-100)." },
          },
          required: ["wasteStreamType", "volumeKg", "purityPercentage"],
        },
      },
      {
        name: "trigger_friction_reduction_protocol",
        description: "Dynamically reallocates network topology layout loads across sovereign mesh nodes when physical anomalies generate systemic stress points.",
        inputSchema: {
          type: "object",
          properties: {
            nodeTarget: { type: "string", description: "The distinct identifier of the node requiring remapping." },
            loadFactor: { type: "number", description: "Current execution constraint strain value (0.0 to 1.0)." },
          },
          required: ["nodeTarget", "loadFactor"],
        },
      },
    ],
  };
});

// 3. Connect incoming tool triggers to their corresponding backend script handlers
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  switch (request.params.name) {
    case "get_systemic_contingency_variables":
      return await handleGetSystemicContingencyVariables();
      
    case "evaluate_resource_autonomy_vector":
      return await handleEvaluateResourceAutonomyVector(request.params.arguments);
      
    case "trigger_friction_reduction_protocol":
      return await handleTriggerFrictionReductionProtocol(request.params.arguments);
      
    default:
      throw new Error(`Tool request path rejected: ${request.params.name} matches no known transdisciplinary taxonomy.`);
  }
});

// 4. Bind the operational engine pipeline to standard standard Input / Output streams
async function runServer() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("🌀 Transdisciplinary MCP Core Server successfully bounded to stdio.");
}

runServer().catch((error) => {
  console.error("❌ CRITICAL UNHANDLED FAULT IN SERVER RUNTIME:", error);
  process.exit(1);
});
# src-index.ts-