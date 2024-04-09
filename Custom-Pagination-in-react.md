https://codesandbox.io/p/sandbox/usepagination-react-hook-momzt?file=%2Fsrc%2FApp.tsx%3A1%2C1-119%2C1

import { useCallback, useEffect, useMemo, useRef, useState } from "react";
import "./styles.css"; 

/**
 * Hook implementing pagination logic.
 * @param data Any list.
 * @param volume Amount of items per page.
 * @param initialPage Page set on first render.
 */
const usePagination = <T extends any>(data: T[], volume: number = 10) => {
  /** All pages in total. */
  const totalPages = useMemo(() => Math.floor(data.length / volume), [
    volume,
    data.length
  ]);
  const [page, setPage] = useState(0);
  /** Data representing one single page. */
  const slicedData = useMemo(
    () => data.slice(page * volume, page * volume + volume),
    [volume, page]
  );

  return { data: slicedData, page, totalPages, setPage };
};

/** USAGE EXAMPLE => */

const d = [
  1,
  2,
  3,
  4,
  5,
  6,
  7,
  8,
  9,
  10,
  11,
  12,
  13,
  14,
  15,
  16,
  17,
  18,
  19,
  20,
  21,
  22,
  23,
  24,
  25,
  26,
  27,
  28,
  29,
  30,
  31,
  32,
  33,
  34,
  35,
  36,
  37,
  38
];

export default function App() {
  // Create pagination.
  const pagination = usePagination(d, 10);

  // Next page handler.
  const onNextPage = useCallback(() => {
    pagination.setPage((prevState: number) => {
      if (prevState < pagination.totalPages) {
        return prevState + 1;
      }

      return prevState;
    });
  }, [pagination.totalPages]);

  // Previous page handler.
  const onPrevPage = useCallback(() => {
    pagination.setPage((prevState: number) => {
      if (prevState > 0) {
        return prevState - 1;
      }

      return prevState;
    });
  }, []);

  return (
    <div className="App">
      <h1>Hello CodeSandbox</h1>
      <h2>Start editing to see some magic happen!</h2>

      {pagination.data.map((item) => (
        <h4>{item}</h4>
      ))}

      <button onClick={onPrevPage} disabled={pagination.page <= 0}>
        Prev page
      </button>
      <button
        onClick={onNextPage}
        disabled={pagination.page === pagination.totalPages}
      >
        Next page
      </button>

      <p>Page: {pagination.page}</p>
      <p>Total Page: {pagination.totalPages}</p>
    </div>
  );
}
