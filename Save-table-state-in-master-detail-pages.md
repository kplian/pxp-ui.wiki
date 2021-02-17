**First init scrollbarref, page state and table state with this:**

    const scrollBarRef = useRef();
    const tableRef = useRef();
    const dispatch = useDispatch();
    const location = useLocation();
    const pageState = useSelector((state) => state.app.pages[location.pathname]);
    const tableState = pageState ? pageState.table : undefined;

**Then you need to save scrollstatus and save table state every time you go to another page:**

     const handleNew = () => {
      dispatch(setScrollState(location.pathname, 0));
      tableRef.current.saveState();
      history.push('/cita/admin/detail');
    };


    onClick: (row) => {
      dispatch(
        setScrollState(
          location.pathname,
          scrollBarRef.current.getScrollTop(),
        ),
      );
      tableRef.current.saveState();
      history.push('/cita/admin/detail/${row.id_usuario}');
    },


**Finally you need to load the params when the page inits:**

    getDataTable: {
      url: 'citas/Dama/listarDama',
      params: tableState || {
        start: '0',
        limit: '20',
        sort: 'id_usuario',
        dir: 'desc',
      },
    },

**And also set scroll after refresh:**

    afterRefresh: () => {
      if (pageState) {
        if (pageState.scrolly > 0) {
          setTimeout(() => {
            scrollBarRef.current.scrollTop(pageState.scrolly);
            dispatch(setScrollState(location.pathname, 0));
          }, 100);
        }
      }
    },



