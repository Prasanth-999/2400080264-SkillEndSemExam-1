import React, { useReducer } from "react";

const initialStudents = [
  { id: 1, name: "Alice", status: "Absent" },
  { id: 2, name: "Bob", status: "Absent" },
  { id: 3, name: "Charlie", status: "Absent" },
];

function reducer(state, action) {
  switch (action.type) {
    case "MARK_PRESENT":
      return state.map((student) =>
        student.id === action.id
          ? { ...student, status: "Present" }
          : student
      );

    case "MARK_ABSENT":
      return state.map((student) =>
        student.id === action.id
          ? { ...student, status: "Absent" }
          : student
      );

    case "RESET":
      return state.map((student) => ({ ...student, status: "Absent" }));

    default:
      return state;
  }
}

export default function AttendanceTracker() {
  const [students, dispatch] = useReducer(reducer, initialStudents);

  return (
    <div style={{ padding: "20px" }}>
      <h2>Student Attendance Tracker</h2>

      <table border="1" cellPadding="10">
        <thead>
          <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Status</th>
            <th>Actions</th>
          </tr>
        </thead>

        <tbody>
          {students.map((student) => (
            <tr key={student.id}>
              <td>{student.id}</td>
              <td>{student.name}</td>
              <td>{student.status}</td>
              <td>
                <button
                  onClick={() =>
                    dispatch({ type: "MARK_PRESENT", id: student.id })
                  }
                >
                  Mark Present
                </button>
                <button
                  onClick={() =>
                    dispatch({ type: "MARK_ABSENT", id: student.id })
                  }
                  style={{ marginLeft: "8px" }}
                >
                  Mark Absent
                </button>
              </td>
            </tr>
          ))}
        </tbody>
      </table>

      <br />
      <button onClick={() => dispatch({ type: "RESET" })}>Reset All</button>
    </div>
  );
}
