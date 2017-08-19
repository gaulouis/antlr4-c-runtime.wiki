Welcome to the antlr4-c-runtime wiki!


Simple C example static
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

    // Attach our listener and walk it
    listener = sql_listener_new();
    antlr_parser_set_handler_listener(parser, listener);
    //antlr_parser_set_handler_error(parser, ...);
    //antlr_parser_set_build_tree(parser, ...);

    // Specify our entry point
    stat_context = sql_parser_parse_statement(parser, &error);
    if (!stat_context) {
        printf("Error: %s\n", error->message);
        antlr_clear_error(&error);
        antlr_object_unref(parser);
        return 2;
    }

    // Free memory
    g_object_unref(parser);
    g_object_unref(stat_context);
    g_object_unref(walker);
    g_object_unref(listener);

    return 0;
}
```


Dynamic example
```C
#include <antlr/runtime.h>

// export ANTLR_MODULE_PATH="$LD_LIBRARY_PATH:/home/user/local/lib/antlr/module"
int
main (int argc, char *argv[])
{
    AntlrError *error = NULL;
    SqlParser *parser;
    
    // load document
    const gchar *filename = "/home/user/Documents/scripts/query.sql";
    parser = antlr_parser_factory("sql");// on linux libsql.so; on Windows sql.dll; use ANTLR_MODULE_PATH
    if (!antlr_parser_load_file(parser, filename)) {
        antlr_object_unref(error);
        return 1;
    }

    // Free memory
    g_object_unref(parser);

    return 0;
}
```
