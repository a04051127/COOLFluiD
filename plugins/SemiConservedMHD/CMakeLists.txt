IF ( NOT CF_HAVE_SINGLE_EXEC )
SET ( MYLIBNAME "SemiConservedMHD" )
ELSE ()
SET ( MYLIBNAME "coolfluid-solver" )
ENDIF()

LIST ( APPEND SemiConservedMHD_files
)

IF ( NOT CF_HAVE_SINGLE_EXEC )
LIST ( APPEND SemiConservedMHD_cflibs Framework )
CF_ADD_PLUGIN_LIBRARY ( SemiConservedMHD )
ELSE()
FOREACH (AFILE ${SemiConservedMHD_files})
LIST(APPEND coolfluid-solver_files ../../plugins/SemiConservedMHD/${AFILE})
ENDFOREACH(AFILE)
LIST ( APPEND coolfluid-solver_cflibs Framework )
ENDIF()

CF_WARN_ORPHAN_FILES()
