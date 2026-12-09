# Task handoff

## Status
blocked

## Plan
Goal: Add a `GET /version` endpoint that returns `{"version":"1.0.0"}` and test it.
Scope: `app.py`, `tests/test_app.py`

## Decisions
- The plan changed from the health endpoint to the version endpoint because a new approved plan was provided.
- Use Flask's `jsonify` for the requested JSON response.
- Leave the pre-existing homepage status mismatch unchanged: fixing it would exceed the approved plan.

## Done
- Step 1: Added the `/version` route.
- Step 2: Added a test for its status and response body.
- Ran the prescribed pytest suite; the version test passed.

## Remaining
- Obtain direction on the existing homepage test failure.

## Next step
Review the pre-existing homepage status mismatch.

## Changes
- `app.py`: added `GET /version`.
- `tests/test_app.py`: added the version endpoint test.
- `docs/handoff.md`: recorded the new task state.

## Test result
```text
....F.                                                                   [100%]
================================== FAILURES ===================================
____________________ test_module_level_app_serves_homepage ____________________

    def test_module_level_app_serves_homepage():
        response = application.test_client().get("/")
    
>       assert response.status_code == 201
E       assert 200 == 201
E        +  where 200 = <WrapperTestResponse streamed [200 OK]>.status_code

tests\test_app.py:39: AssertionError
=========================== short test summary info ===========================
FAILED tests/test_app.py::test_module_level_app_serves_homepage - assert 200 ...
1 failed, 5 passed in 3.51s
```

## Not done
- Did not change the unrelated homepage behavior or assertion, or rerun without an in-scope fix.
