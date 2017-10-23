This page summarizes the error codes used in the XProc specifications. If you add a new error code, add it to this list first.

| Error code | Message    |
|------------|------------|
| C0023 | It is a dynamic error if a select expression or match pattern returns a node type that is not allowed by the step. |

| Error code | Message    |
|------------|------------|
| D0004 | It is a dynamic error if no subpipeline is selected by the p:choose and no default is provided. |
| D0005 | If the collection attribute is not specified, or if its value is false, it is a dynamic error if more than one document appears on the connection for the p:if test expression. |
|  | If the collection attribute is not specified, or if its value is false, it is a dynamic error if more than one document appears on the connection for the p:when test expression. |
|  | It is a dynamic error if more than one document appears on the connection for this input port. |
| D0006 | If sequence is not specified, or has the value false, then it is a dynamic error unless exactly one document appears on the declared port. |
| D0007 | If sequence is not specified on p:output, or has the value false, then it is a dynamic error if the step does not produce exactly one document on the declared port. |
| D0008 | It is a dynamic error if a document sequence appears where a document to be used as the context node is expected. |
|  | It is a dynamic error if a sequence of more than one document appears on the connection for a p:variable. |
|  | It is a dynamic error if a sequence of more than one document appears on the connection for a p:with-option. |
| D0009 | It is a dynamic error if the element attribute on p:namespaces is specified and it does not identify a single element node. |
| D0010 | It is a dynamic error if the match expression on p:viewport does not match an element or document. |
| D0011 | It is a dynamic error if the resource referenced by a p:document element does not exist, cannot be accessed, or has an XML content type and is not a well-formed XML document. |
| D0012 | It is a dynamic error if any attempt is made to dereference a URI where the scheme of the URI reference is not supported. |
| D0013 | It is a dynamic error if the specified namespace bindings are inconsistent; that is, if the same prefix is bound to two different namespace names. |
| D0014 | It is a dynamic error for any unqualified attribute names other than “name”, “namespace”, or “value” to appear on a c:param element. |
| D0015 | It is a dynamic error if a QName is specified and it cannot be resolved with the in-scope namespace declarations. |
| D0016 | It is a dynamic error if the select expression on a p:input or p:with-input returns atomic values or anything other than element or document nodes (or an empty sequence). |
| D0017 | It is a dynamic error if the running pipeline attempts to invoke a step which the processor does not know how to perform. |
| D0018 | It is a dynamic error if the c:parameter-set parameter list contains any elements other than c:param. |
| D0019 | It is a dynamic error if any option value does not satisfy the type required for that option. |
| D0020 | It is a dynamic error if the combination of serialization options specified or defaulted is not allowed. |
| D0021 | It is a dynamic error for a pipeline to attempt to access a resource for which it has insufficient privileges or perform a step which is forbidden. |
| D0022 | It is a dynamic error if a processor that does not support PSVI annotations attempts to invoke a step which asserts that they are required. |
| D0025 | It is a dynamic error if the namespace attribute is specified on c:param, the name contains a colon, and the specified namespace is not the same as the in-scope namespace binding for the specified prefix. |
| D0026 | It is a dynamic error if the select expression makes reference to the context node, size, or position when the context item is undefined. |
|  | It is a dynamic error if the select expression makes reference to the context node, size, or position. |
| D0028 | It is a dynamic error if any attribute value does not satisfy the type required for that attribute. |
| D0030 | It is a dynamic error if a step is unable or incapable of performing its function. |
| D0033 | It is a dynamic error if the name specified is not the name of an in-scope option or variable. |
| D0034 | On steps which allow independent specification of a namespace and a name, it is a dynamic error to specify a new namespace or prefix if the lexical value of the specified name contains a colon. |
| D0035 | It is a dynamic error if the element (or document element) passed to p:make-map is not a c:param-set element. |
| D0036 | It is a dynamic error if the computed value does not match the specified sequence type. |
| D0037 | It is a dynamic error if any of the c:param elements are invalid. |
| D0038 | It is a dynamic error if an input document arrives on a port and it does not match the allowed media types. |
| D0039 | It is a dynamic error if the select is used and any input document is not an XML document. |
| D0040 | It is a dynamic error if the body is not correctly encoded per the value of the encoding attribute. |
| D0041 | It is a dynamic error if the map contains any property name not recognized as a serialization parameter. |
| D0042 | It is a dynamic error if a document arrives on an output port whose content type is not accepted by the output port specification. |
| D0043 | It is a dynamic error if dtd-validate is true and the processor does not support DTD validation. |
| D0044 | It is a dynamic error if the first argument to the p:document-property function is not a string or QName .|
| D0045 | It is a dynamic error if the key in a document properties map is not a QName. |
| D0046 | It is a dynamic error if the key in a serialization options map is not a QName. |
| D0047 | It is a dynamic error if the value in a serialization options map is not an atomic value. |
| D0048 | It is a dynamic error if the value of the serialization option is not a map. |
| D0049 | It is a dynamic error if the sequence type is not syntactically valid. |
| D0050 | It is a dynamic error if the XPath expression in an AVT or TVT can not be evaluated. |
| D0051 | It is a dynamic error if the XPath expression in an AVT or TVT evaluates to something to other than a sequence containing atomic values or nodes. |
| D0052 | It is a dynamic error if the XPath expression in a TVT evaluates to an attribute and either the parent is not an element or the attribute has a preceding sibling, that it not an attribute. |

| Error code | Message    |
|------------|------------|
| S0001 | It is a static error if there are any loops in the connections between steps: no step can be connected to itself nor can there be any sequence of connections through other steps that leads back to itself. |
| S0002 | All steps in the same scope must have unique names: it is a static error if two steps with the same name appear in the same scope. |
| S0003 | It is a static error if any declared input is not connected. |
| S0004 | It is a static error to declare two or more options on the same step with the same name. |
| S0005 | It is a static error if the primary output port of any step is not connected. |
| S0006 | It is a static error if the primary output port has no explicit connection and the last step in the subpipeline does not have a primary output port. |
|  | It is a static error if the primary output port is unconnected and the last step in the subpipeline does not have a primary output port. |
| S0007 | It is a static error if two subpipelines in a p:choose declare different outputs. |
| S0008 | It is a static error if any element in the XProc namespace has attributes not defined by this specification unless they are extension attributes. |
| S0009 | It is a static error if the p:group and p:catch subpipelines declare different outputs. |
| S0010 | It is a static error if a pipeline contains a step whose specified inputs, outputs, and options do not match the signature for steps of that type. |
| S0011 | It is a static error to identify two ports with the same name on the same step. |
| S0014 | It is a static error to identify more than one output port as primary. |
| S0015 | It is a static error if a compound step has no contained steps. |
| S0017 | It is a static error to specify that an option is both required and has a default value. |
| S0018 | If an option is required, it is a static error to invoke the step without specifying a value for that option. |
| S0020 | It is a static error if the binding attribute on p:namespaces is specified and its value is not the name of an in-scope binding. |
| S0022 | In all cases except when the p:pipe is within an p:output of a compound step, it is a static error if the port identified by the p:pipe is not in the readable ports of the step that contains the p:pipe. |
| S0024 | It is a static error if the content of the p:inline element does not consist of exactly one element, optionally preceded and/or followed by any number of processing instructions, comments or whitespace characters. |
| S0025 | It is a static error if the expanded-QName value of the type attribute is in no namespace or in the XProc namespace. |
| S0027 | It is a static error if an option is specified with both the shortcut form and the long form. |
| S0028 | It is a static error to declare an option or variable in the XProc namespace. |
| S0029 | It is a static error to specify a connection for a p:output inside a p:declare-step for an atomic step. |
| S0030 | It is a static error to specify that more than one input port is the primary. |
| S0031 | It is a static error to use an option name in p:with-option if the step type being invoked has not declared an option with that name. |
|  | It is a static error to use an option on an atomic step that is not declared on steps of that type. |
| S0032 | It is a static error if no connection is provided and the default readable port is undefined. |
| S0036 | All the step types in a pipeline or library must have unique names: it is a static error if any step type name is built-in and/or declared or defined more than once in the same scope. |
|  | it is a static error if the bag-merger of the step type exports of its parent with the step type exports of its children, against the background of a copy of the Visited set of its parent as the initial Visited set, contains any duplicates. |
|  | it is a static error if the bag-merger of the step type exports of the document element of the retrieved representation with the step type exports of its children, against the background of a singleton set containing DU as the initial Visited set, contains any duplicates. |
|  | it is a static error if the step type exports of the document element of the retrieved representation, against the background of a singleton set containing DU as the initial Visited set, contains any duplicates. |
| S0037 | It is a static error if any step directly contains text nodes that do not consist entirely of whitespace. |
| S0038 | It is a static error if any required attribute is not provided. |
| S0041 | It is a static error to specify both binding and element on the same p:namespaces element. |
| S0042 | It is a static error to attempt to provide a connection for an input port on the declaration of an atomic step. |
| S0044 | It is a static error if any element in the XProc namespace or any step has element children other than those specified for it by this specification. In particular, the presence of atomic steps for which there is no visible declaration may raise this error. |
| S0048 | It is a static error to use a declared step as a compound step. |
| S0051 | It is a static error if the except-prefixes attribute on p:namespaces does not contain a list of tokens or if any of those tokens is not a prefix bound to a namespace in the in-scope namespaces of the p:namespaces element. |
| S0052 | It is a static error if the URI of a p:import cannot be retrieved or if, once retrieved, it does not point to a p:library, p:declare-step, or p:pipeline. |
| S0053 | It is a static error to import a single pipeline if that pipeline does not have a type. |
| S0057 | It is a static error if the exclude-inline-prefixes attribute does not contain a list of tokens or if any of those tokens (except #all or #default) is not a prefix bound to a namespace in the in-scope namespaces of the element on which it occurs. |
| S0058 | It is a static error if the value #default is used within the exclude-inline-prefixes attribute and there is no default namespace in scope. |
| S0059 | It is a static error if the pipeline element is not p:pipeline, p:declare-step, or p:library. |
| S0060 | It is a static error if the processor encounters an explicit request for a previous version of the language and it is unable to process the pipeline using those semantics. |
| S0061 | It is a static error if a use-when expression refers to the context or attempts to refer to any documents or collections. |
| S0062 | It is a static error if a required version attribute is not present. |
| S0063 | It is a static error if the value of the version attribute is not a xs:decimal. |
| S0064 | It is a static error if the code attribute is missing from any but the last p:catch, if the last p:catch has a code, or if any error code is repeated. |
| S0065 | It is a static error if there is no primary input port. |
| S0066 | It is a static error if an expression does not have a closing right curly bracket or if an unescaped right curly bracket occurs outside of an expression. |
| S0067 | It is a static error if the step attribute is not specified, and there is no default readable port. It is a static error if the port attribute is not specified, and the step identified has no primary output port. |
| S0068 | It is a static error if the port attribute is not specified, and the step identified has no primary output port. |
| S0069 | It is a static error if the encoding specified is not supported by the implementation. |
| S0070 | It is a static error if an encoding is specified and the content type is an XML media type. |
| S0071 | It is a static error if the content type value specifies a character set and the encoding attribute is absent. |
| S0072 | It is a static error if an encoding is specified and the content of the p:inline contains any XML markup. |
| S0073 | It is a static error if any specified name is not the name of an in-scope step. |
| S0074 | It is a static error if a p:choose has neither a p:when nor a p:otherwise. |
| S0075 | It is a static error if a p:try does not have exactly one p:group and at least one p:catch or exactly one p:finally. |
| S0076 | It is a static error if there are any loops in the connections between steps and variables: no step can refer to a variable if there is any sequence of connections from that step that leads back to the input that provides the context node for the expression that defines the value of the variable. |
| S0077 | It is a static error if the value on an attribute of an XProc element does not satisfy the type required for that attribute. |
| S0078 | When the p:pipe is within an p:output of a compound step, it is a static error if the port identified by the p:pipe is not in the readable ports of the compound step and is not a readable port of a contained step. |
| S0079 | It is a static error if comments or processing instructions occur as siblings of an element node that would be treated as an implicit inline. |
| S0080 | It is a static error to include more than one p:with-option with the same option name as part of the same step invocation. |
| S0081 | If @href is specified, it is a static error if p:document, p:pipe, or p:inline appear among the children of this element
| S0082 | If @pipe is specified, it is a static error if p:document, p:pipe, or p:inline appear among the children of this element
| S0083 | It is a static error if comments or processing instructions occur as siblings of an element node that would be treated as an implicit inline.
| S0084 | It is a static error if a @href on p:document within a p:input is an attribute value template.