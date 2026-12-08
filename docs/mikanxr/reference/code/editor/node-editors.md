---
title: "NodeEditors"
sidebar_position: 4
draft: true
---

# NodeEditors

## Graph model

- `NodeGraph`
- `GraphPage`
- `NodeEvaluator`
- `NodeError`
- `NodeGraphHistory`
- `NodeGraphFileTypes`

## Graph kinds

- `CompositorNodeGraph`
- `MaterialNodeGraph`
- `MaterialFunctionPage`
- `ShapeNodeGraph`

## Nodes

### Base and utility nodes

- `Node`
- `EventNode`
- `VariableNode`
- `ArrayNode`
- `CommentNode`
- `TimeNode`
- `MousePosNode`

### Compositor nodes

- `DrawLayerNode`
- `DrawShapesNode`
- `DrawShapeMeshNode`
- `ApplyMaterialNode`
- `DepthMaskNode`
- `DepthOfFieldNode`
- `MatteDepthRefineNode`
- `WriteDepthNode`

### Source nodes

- `TextureNode`
- `VideoTextureNode`
- `TextureSourceNode`
- `ColorTextureSourceNode`
- `DepthTextureSourceNode`
- `ModelNode`
- `MaterialNode`
- `StencilNode`
- `ShapeNode`

### Shader nodes

- `ShaderNode`
- `ShaderMathNode`
- `ShaderConstantNode`
- `ShaderParameterNode`
- `ShaderTextureSampleNode`
- `ShaderIfNode`
- `ShaderSwizzleNode`
- `ShaderCustomExpressionNode`
- `ShaderFunctionNodes`
- `MaterialOutputNode`
- `MaterialNodeLibrary`

## Pins and links

- `NodePin`
- `NodeLink`
- `FlowPin`
- `ValuePin`
- `FloatPin`
- `IntPin`
- `BoolPin`
- `TexturePin`
- `ArrayPin`
- `PropertyPin`
- `ShaderValuePin`

## Graph properties

- `GraphProperty`
- `GraphValueProperty`
- `GraphTextureProperty`
- `GraphMaterialProperty`
- `GraphModelProperty`
- `GraphStencilProperty`
- `GraphShapeProperty`
- `GraphArrayProperty`

## Material compiler

- `MaterialCompiler`
- `MaterialCompileResult`
- `MaterialDomain`
- `IShaderWriter`
- `GlslShaderWriter`
- `ShaderValueType`
- `ShaderMathOpTable`

## Editor windows

- `NodeEditorWindow`
- `CompositorNodeEditorWindow`
- `MaterialNodeEditorWindow`
- `MaterialPreviewPanel`
- `ShapeNodeEditorWindow`

## Data sources

- `TextureSourceListDataSource`

## Tests
