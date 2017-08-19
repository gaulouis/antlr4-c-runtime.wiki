Welcome to the antlr4-c-runtime wiki!


Simple C example
```C
#include <antlr/runtime.h>
#include "sql-antlr.h" // SqlLexer, SqlParser, SqlContextStatement, SqlListener

int
main (int argc, char *argv[])
{
    AntlrError *error = NULL;
    SqlParser *parser;
    AntlrParseTreeWalker *walker;
    SqlContextStatement *stat_context = NULL;
    SqlListener *listener;
    
    // load document
    const gchar *filename = "/home/user/Documents/scripts/query.sql";
    parser = sql_parser_new_from_file( filename, &error);
    if (!parser) {
        antlr_object_unref(error);
        return 1;
    }

    // Specify our entry point
    stat_context = sql_parser_parse_statement(parser, &error);
    if (!stat_context) {
        printf("Error: %s\n", error->message);
        antlr_clear_error(&error);
    }

    // Walk it and attach our listener
    walker = antlr_parse_tree_walker_new();
    listener = sql_listener_new();
    antlr_parse_tree_walker_walk(walker,
                                 ANTLR_PARSE_TREE_LISTENER(listener),
                                 ANTLR_PARSER_RULE_CONTEXT(stat_context));

    // Free memory
    g_object_unref(parser);
    g_object_unref(stat_context);
    g_object_unref(walker);
    g_object_unref(listener);

    return 0;
}
```
